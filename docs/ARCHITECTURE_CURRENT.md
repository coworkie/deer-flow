# Current architecture (DeerFlow 2.0)

This document describes the architecture that is in the tree today. It is a
read of the code, not a target design. DeerFlow 2.0 is a ground-up rewrite and
shares no code with the 1.x Deep Research graph (`README.md`). The older
`backend/docs/ARCHITECTURE.md` still describes an eight-step middleware list
that the factory no longer builds; the chain below is taken from
`build_middlewares` and `_build_runtime_middlewares`.

The shape that matters for a later rewrite: there is **one lead agent**,
compiled by LangChain `create_agent` into a model/tools loop. Planning,
research, coding, and reporting are not separate graph nodes. They are prompt
sections, skills, tools, and optional subagents hanging off that loop.

## 1. Purpose and system shape

DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **F**low) is
an agent harness: a LangGraph runtime that gives one lead agent a filesystem,
memory, skills, sandboxes, and the ability to spawn subagents
(`README.md`). The published package is `deerflow-harness`
(`backend/packages/harness/deerflow/`). The Gateway and IM channels live in
unpublished `backend/app/` and import the harness. The harness never imports
`app.*` (`backend/AGENTS.md`, enforced by `backend/tests/test_harness_boundary.py`).

In every deployment the agent runtime is embedded in the Gateway. Nginx is the
browser entry point. A separate LangGraph server is not the default process.

```mermaid
flowchart LR
  subgraph clients [Clients]
    browser[Next.js UI]
    im[IM channels]
    gh[GitHub webhooks]
    sched[Scheduler]
    embed[DeerFlowClient / TUI]
  end

  nginx[Nginx :2026]
  gw[Gateway FastAPI :8001]
  harness[deerflow-harness lead graph]

  browser --> nginx
  nginx -->|"/"| fe[Frontend :3000]
  nginx -->|"/api/* and /api/langgraph/*"| gw
  im --> gw
  gh --> gw
  sched --> gw
  embed --> harness
  gw --> harness

  harness --> llm[Chat model factory]
  harness --> tools[Tools, MCP, skills]
  harness --> sbx[Sandbox provider]
  harness --> ckpt[(Checkpointer)]
  harness --> mem[Memory backend]
  gw --> sql[(SQL persistence)]
  gw --> bridge[Run stream bridge]
  gw --> events[(Run event store)]
```

| Process | Port | Role |
| --- | --- | --- |
| Nginx | 2026 | Single browser entry. Serves the frontend and proxies `/api/*`. Rewrites `/api/langgraph/*` to the Gateway's native `/api/*` (`docker/nginx/nginx.conf`, `AGENTS.md`). |
| Gateway | 8001 | FastAPI app (`backend/app/gateway/app.py`). REST API, auth, run admission, embedded agent runtime, IM channels. |
| Frontend | 3000 | Next.js App Router UI (`frontend/`). |
| Provisioner | 8002 | Optional. Used for provisioner or Kubernetes sandboxes (`AGENTS.md`, `docker/docker-compose.yaml` service `provisioner`). |
| Redis | — | Optional stream bridge and checkpoint-history cache (`docker/docker-compose.yaml` service `redis`). |

`make dev` (local) and `make docker-start` / `docker/docker-compose.yaml`
(nginx, frontend, gateway, provisioner, redis) are the two supported ways to
run the stack. `langgraph.json` still points `lead_agent` at
`deerflow.agents:make_lead_agent` and names a checkpointer and a Studio HTTP
app, for LangGraph Studio and SDK compatibility. Scripts and Docker do not
start that as the service entrypoint (`backend/docs/ARCHITECTURE.md` states
the same; the factory itself is `make_lead_agent` in
`backend/packages/harness/deerflow/agents/__init__.py`).

## 2. Package boundaries

| Path | Owns |
| --- | --- |
| `backend/packages/harness/deerflow/` | Agents, runtime, tools, sandbox, models, MCP, skills, config, persistence. Import `deerflow.*`. |
| `backend/packages/extension-api/` | Public extension contract (`deerflow_extension_api`). Extensions must not depend on Gateway internals. |
| `backend/app/gateway/` | FastAPI app, routers, auth, run admission. |
| `backend/app/channels/` | IM connectors (Feishu, Slack, Telegram, Discord, DingTalk, WeCom, WeChat, QQ, GitHub, Buzz). |
| `frontend/` | Next.js workspace UI. Talks to the Gateway with the LangGraph SDK plus REST. |
| `skills/public/`, `skills/custom/` | Skill packages (`SKILL.md` plus scripts). `custom/` is gitignored. |
| `examples/deerflow-extension-*/` | Installable extension examples. Not loaded unless listed under `plugins:` in `config.yaml`. |
| `contracts/` | JSON contracts shared by backend and frontend (run events, goals, subagent status, skills, knowledge sources). |
| `config.example.yaml` | Operator template. Runtime `config.yaml` and `extensions_config.json` are gitignored copies. |

Two hosts drive the same lead factory:

- The Gateway run worker (`backend/packages/harness/deerflow/runtime/runs/worker.py`)
  calls `assemble_lead_agent` and streams the graph with `graph.astream`.
- `DeerFlowClient` (`backend/packages/harness/deerflow/client.py`) runs the
  harness without HTTP and returns the same response schemas as the Gateway
  routes. The TUI is another embedded host (`backend/packages/harness/deerflow/tui/`).

`make_lead_agent(config)` is the LangGraph Server ABI: it returns only the
compiled graph. `assemble_lead_agent` returns the graph plus an assembly
descriptor (effective model, prompt, tools, middleware, policies) for the
worker and for extension observers
(`backend/packages/harness/deerflow/agents/lead_agent/agent.py`).

## 3. One run, from admission to the graph

```mermaid
flowchart TD
  input[User message, IM event, schedule, or webhook] --> admit[Gateway admission]
  admit --> strip[Strip client-supplied server keys]
  admit --> pin[Pin project context, identity, interaction policy]
  pin --> worker[Run worker]
  worker --> asm[assemble_lead_agent]
  asm --> graph[create_agent graph]

  subgraph loop [Per turn]
    direction TB
    ba[before_agent hooks once per invocation] --> bm[before_model nodes]
    bm --> model[model node]
    model --> am[after_model nodes]
    am --> decision{Tool calls?}
    decision -->|none| after[after_agent then run end]
    decision -->|ask_clarification| endTurn[Command goto END]
    decision -->|approval required| hitl[langgraph interrupt]
    hitl --> tools
    decision -->|other| tools[tools node]
    tools --> sub{task or batch_task?}
    sub -->|task| child[In-process subagent graph]
    sub -->|batch_task| batch[Durable batch rows]
    sub -->|no| bm
    child --> bm
  end

  graph --> loop
  after --> ckpt[(Checkpoint)]
  after --> stream[SSE via stream bridge]
  after --> goal{Active goal?}
  goal -->|yes| eval[evaluate_goal_completion]
  eval -->|not met and budget remains| worker
  eval -->|met or capped| outcome[goal_outcome on checkpoint]
```

Admission lives in the Gateway, not in the graph. The Gateway is the trust
boundary (`backend/app/gateway/AGENTS.md`):

- Identity comes from the server (session, PAT, or internal channel auth).
  Client-supplied identity keys are stripped.
- Server-owned run-context keys (project pin, scheduler capability,
  conversation reader, guardrail decisions, and similar) are admitted only
  from internally authenticated callers.
- Thread state fields that only the server may write (sandbox, thread data,
  viewed images, goal outcome) are rejected when a client sends them.
- One writer per thread. A run, a checkpoint write, an artifact write, a
  branch, and a delete share one durable uniqueness constraint
  (`RunManager.reserve_thread_operation` /
  `services.reserve_checkpoint_write`).

The worker (`runtime/runs/worker.py`) then:

1. Publishes `metadata` (`run_id`, `thread_id`) on the stream bridge. The
   frontend `useStream` consumer needs both.
2. Builds the lead agent with `assemble_lead_agent`. A run keeps the
   `AppConfig` snapshot it started with. A later edit of `config.yaml` does
   not change an active run (`deerflow/config/AGENTS.md`).
3. Drives `agent.astream`, not `astream_events`. The module header says
   `astream` is what produces full `values` together with the other modes.
4. Writes checkpoints through the process checkpointer and records run events
   in the journal / event store.
5. On a clean end, may ask the goal evaluator whether a persisted objective
   is satisfied (`runtime/goal.py`). Goal synthesis itself is read-only; the
   Gateway route owns the checkpoint write (`runtime/AGENTS.md`).

Public stream modes are `values`, `messages-tuple`, `updates`, `debug`,
`tasks`, `checkpoints`, and `custom`
(`deerflow/runtime/stream_modes.py`). `messages-tuple` is mapped to LangGraph's
`messages` mode before the graph sees it. Unsupported modes fail before the
request. The frontend treats a replay gap as "reload and rejoin", not as run
completion (`frontend/src/AGENTS.md`).

## 4. The lead graph

There is no hand-written `StateGraph` of planner, researcher, coder, and
reporter nodes. Both the lead and each subagent are LangChain
`create_agent(...)` graphs (`lead_agent/agent.py`, `subagents/executor.py`).

`deerflow/subagents/turn_budget.py` documents the compiled shape, because
LangGraph's `recursion_limit` counts super-steps and `create_agent` compiles
every middleware lifecycle hook into its own node:

```text
before_agent → (before_model* → model → after_model* → tools)* → after_agent
```

Confirmed node names in that module:

- `{middleware}.before_model` and `{middleware}.after_model` (one node per
  hook pair a middleware actually overrides).
- `model` — the chat-model call.
- `tools` — the tool node. `SubagentExecutor` looks this node up by name
  (`agent.get_graph().nodes.get("tools")`).
- `before_agent` / `after_agent` — once per invocation, not once per turn.

A turn that answers with no tool calls skips `tools` but still pays
`before_model + model + after_model`. `wrap_model_call` and `wrap_tool_call`
are not extra nodes; they wrap the model call and the tool call. Registration
order is outermost-first for those wrappers
(`agents/middlewares/AGENTS.md`). `after_model` runs in reverse registration
order, which is why `SafetyFinishReasonMiddleware` is registered late and
therefore runs first among `after_model` hooks.

`ClarificationMiddleware` does not use LangGraph `interrupt()`. On
`ask_clarification` it returns `Command(update=..., goto=END)`
(`clarification_middleware.py`), which ends the invocation and waits for the
next user message. `ToolApprovalMiddleware` does call `langgraph.types.interrupt`
(`approvals/middleware.py`) and pauses the checkpoint until the client
resumes the run.

The same factory builds three variants of the lead:

| Variant | How it is selected | What changes |
| --- | --- | --- |
| Default lead | No `agent_name` | Full tool list, skills, optional subagents. No `update_agent`. |
| Custom agent | `agent_name` plus `load_agent_config` | Own `SOUL.md`, `tool_groups`, skill allowlist, model, memory flag. May call `update_agent`, except on webhook channels. |
| Bootstrap | `is_bootstrap` | Narrow skill set (`bootstrap`), extra `setup_agent` tool, does not own the thread skill projection. Used to create the first custom agent. |

Custom agents are data (SOUL plus config), not a second graph class. Webhook
channels (currently `github`) withhold `update_agent` so an external commenter
cannot rewrite the agent's tools or SOUL (`_assemble_lead_agent` in
`lead_agent/agent.py`).

`create_deerflow_agent` in `agents/factory.py` is the SDK-level factory: plain
arguments, no YAML load. The Gateway path does not use it for the lead; it
calls `create_agent` directly after `build_middlewares`.

## 5. Thread state

`ThreadState` extends LangChain `AgentState`
(`deerflow/agents/thread_state.py`). `messages` comes from `AgentState`.
DeerFlow adds:

| Field | Reducer / rule | Written by |
| --- | --- | --- |
| `sandbox` | `merge_sandbox`. Same id is idempotent; two different ids in one step raise. | Sandbox middleware and sandbox tools. |
| `thread_data` | Last write. Paths for workspace, uploads, outputs. | `ThreadDataMiddleware`. |
| `title` | Last write. | `TitleMiddleware`. |
| `artifacts` | Ordered dedupe of path strings. Non-strings are dropped. | File presentation and artifact capture. |
| `todos` | Last non-`None` list wins. `None` means "untouched". | Todo middleware when plan mode is on. |
| `goal` | Last non-`None` value. An ordinary update does not clear an active goal. | Gateway goal routes, not the model. |
| `goal_outcome` | Server-owned. Latest met goal. | Checkpoint write that clears a satisfied goal. |
| `applied_run_inputs` | Last write. | Run-input middleware (queue / steer). |
| `uploaded_files` | Last write. | Uploads middleware. |
| `viewed_images` | Merge by path; empty dict clears; updated keys move to newest. Bytes are not stored. | `ViewImageMiddleware`. |
| `promoted` | Deferred-tool names scoped by catalog hash and turn id. | `tool_search` and `DeferredToolFilterMiddleware`. |
| `delegations` | Upsert by `(run_id, tool-call id, dispatch message id)`. Terminal status is never downgraded. Capped at 50. | Task tool and `DurableContextMiddleware`. |
| `skill_context` | Loaded skill names captured before compaction. | Skill activation and durable context. |
| `tool_artifacts` | Handle registry, with a ceiling and an explicit trim op. | `ArtifactCaptureMiddleware`. |
| `tool_artifact_processed` | Deduped ids of artifacts already consumed. | Artifact capture. |
| `task_notes` | `TaskNotesChannel` plus `merge_task_notes`. | Task-continuity tools, when enabled. |
| `task_history` | Last write. | Task continuity. |
| `summary_text` | Last write. | Summarization middleware. |
| `background_tasks` | Last write. | MCP task runtime. |
| `imported_history` | Server-owned channel name. | History import. |

Checkpoint channel mode is `full` or `delta`, frozen for the process lifetime
(`runtime/checkpoint_mode.py`, frozen inside `assemble_lead_agent`). In
`delta` mode, `messages` uses a `DeltaChannel` whose reducer is
`merge_message_writes`, which keeps LangGraph's public `add_messages`
behavior (ids, `RemoveMessage`, `REMOVE_ALL_MESSAGES`). A client cannot
switch the mode: the first freeze takes the app config, and a later mismatch
fails closed. Delta snapshot frequency is frozen the same way and is not a
client-injectable key.

Project instructions and the document-shelf index are **not** state fields.
At admission the Gateway writes a server-owned runtime-context pin.
`DynamicContextMiddleware.wrap_model_call` renders one transient `HumanMessage`
per model call and does not checkpoint it (`backend/docs/ARCHITECTURE.md`
projects section; middleware in `dynamic_context_middleware.py`).

## 6. Middleware chain

The chain is the real control surface. Order is behavior
(`agents/middlewares/AGENTS.md`).

### Shared by lead and subagents

`_build_runtime_middlewares` in
`agents/middlewares/tool_error_handling_middleware.py` builds three layers.
Listed outer to inner for model wrappers:

1. `InputSanitizationMiddleware` — encodes framework-looking tags in user text.
2. `KnowledgeScopeMiddleware` — binds retrieval to the admitted scope.
3. `ToolOutputBudgetMiddleware` — truncates oversized tool output.
4. `ToolResultSanitizationMiddleware` — neutralizes tags in remote tool results (`web_search`, `web_fetch`).
5. `PiiRedactionMiddleware` — only when `pii_redaction.enabled`. Innermost of this layer so disk copies of tool output are already redacted.

Then `before_agent` hooks:

6. `ThreadDataMiddleware` — workspace / uploads / outputs paths.
7. `UploadsMiddleware` — lead only (`include_uploads=True`).
8. `SandboxMiddleware` — acquire the sandbox and project skills into it.

Then the tool-wrapper tail. First registered is the outermost `wrap_tool_call`:

9. `DanglingToolCallMiddleware` — patches tool calls that never received a result. Both `build_lead_runtime_middlewares` and `build_subagent_runtime_middlewares` pass `include_dangling_tool_call_patch=True`.
10. `LLMErrorHandlingMiddleware` — turns provider exceptions and empty stop responses into messages the graph can finish. Retries once.
11. `ToolReceiptMiddleware` — when receipts are enabled. Outermost so a denied or short-circuited call still gets a receipt.
12. `ArtifactResolutionMiddleware` — when tool artifacts are enabled. Resolves handles in arguments before policy checks.
13. `GuardrailMiddleware` via `GuardrailAuthorizationAdapter` — when `authorization.enabled`.
14. `GuardrailMiddleware` again — when an explicit `guardrails.provider` is configured. Independent of authorization.
15. `SandboxAuditMiddleware` — command classification. Defense in depth; the sandbox is the isolation boundary.
16. `ReadBeforeWriteMiddleware` — when enabled. Blocks writes to files the model has not read at the current version.
17. `HarnessGuardMiddleware` — when enabled. Tool-loop interceptor.
18. `ToolProgressMiddleware` — when enabled. Sees the result error-handling produced.
19. `ToolErrorHandlingMiddleware` — converts tool exceptions into `ToolMessage`s and stamps `deerflow_tool_meta`.
20. `ArtifactCaptureMiddleware` — records lightweight artifact metadata. `before_model`, so its list position does not change tool wrapping.

Subagents call `build_subagent_runtime_middlewares`, which skips uploads
(`include_uploads=False`) and renders receipts with `receipts_render_mode="always"`.
The dangling-tool-call patch stays on. The lead uses the configured receipt
render mode, which defaults to rendering the ledger only while processing
subagent results.

### Lead-only, appended by `build_middlewares`

`lead_agent/agent.py::build_middlewares` appends, in this order:

21. `DynamicContextMiddleware` — date, memory, project pin, client hints, as a request-only human message so the system prompt stays static for prefix caching.
22. `SkillActivationMiddleware` — if the user message starts with `/skill-name`, load that `SKILL.md`.
23. `DeferredToolPromotionAuditMiddleware` — when deferred tools exist.
24. `DurableContextMiddleware` — re-injects delegations, loaded skills, and summary after compaction. Summaries do not carry those themselves.
25. `SummarizationMiddleware` — when summarization is enabled. A separate summary model may generate the summary; the trigger fraction follows the model that is running the turn.
26. Todo-list middleware — only when `is_plan_mode` is true.
27. `TokenUsageMiddleware` — when token usage tracking is enabled.
28. `TitleMiddleware` — auto-titles the thread.
29. `MemoryMiddleware` — passive capture. Skipped in tool-mode memory unless the backend requires passive writes.
30. `ViewImageMiddleware` — only if the resolved model has `supports_vision`.
31. MCP routing middleware — advisory auto-promotion from routing metadata. Must sit before the deferred filter.
32. `DeferredToolFilterMiddleware` — hides deferred tool schemas until `tool_search` promotes them.
33. `SystemMessageCoalescingMiddleware` — one leading system message, for strict providers.
34. `LoopDetectionMiddleware` — when enabled.
35. `SubagentLimitMiddleware` — when subagents are enabled. Caps concurrent and total delegations per run.
36. `TokenBudgetMiddleware` — when enabled.
37. `CompletedSubagentUsageMiddleware` — when both token budget and token usage are enabled. Folds finished child usage into the budget.
38. `ModelContentCompatibilityMiddleware` — request-view rewrite of URL-sourced file/image blocks. Checkpoints keep the original.
39. Custom middlewares passed by the caller, then middlewares declared in config with `scope: lead`.
40. `TerminalResponseMiddleware` — fallback when a post-tool response has no visible text.
41. `ModelLengthFinishReasonMiddleware` — stamps `stop_reason=model_length_capped` and suppresses tool calls on a length-capped final response.
42. `SafetyFinishReasonMiddleware` — when enabled. Registered here so reverse-order `after_model` runs it first and clears tool calls before the other guards.
43. `ClarificationMiddleware` — always last among the built-ins.
44. `RunInputAdmissionMiddleware` (inserted at index 0) and `RunInputMiddleware` (appended) — only when this run has queue/steer input control. `after_agent` is reverse order, so the continue-or-stop decision runs before sandbox cleanup.

`ToolApprovalMiddleware` is inserted after artifact resolution, not at the
tail, so edited arguments are authorized before the tool runs
(`_insert_hitl_approval_middleware`). It is omitted when
`hitl_approval.enabled` is not true.

Extension middleware is merged once, at the end, by `compose_with_extensions`
(`deerflow/extensions/stack.py`). Contributors declare a semantic placement.
`IsolatedMiddleware` contains a failing extension so one plugin does not fail
the run. `extensions/ordering.py` checks the finished chain.

## 7. Planning, research, coding, reporting, and human gates

These are behaviors of the lead loop, not agents with their own nodes.

### Planning

Plan mode is a run flag, `is_plan_mode`. When set, `_create_todo_list_middleware`
adds the todo middleware and the `write_todos` tool
(`lead_agent/agent.py`, prompts in `agents/factory.py`). The prompt tells the
model to use it for work of three or more steps and to keep `completed`
truthful. Todo status is a state field, not something readers infer from
prose.

A thread may also carry a `goal` (`agents/goal_state.py`): an objective plus
continuation counters. After a run, `evaluate_goal_completion`
(`runtime/goal.py`) asks a model for a JSON verdict (`satisfied`, `blocker`,
`reason`). The Gateway persists the outcome. If the goal is unmet and the
continuation budget remains, another run is started. Blockers include
`missing_evidence`, `needs_user_input`, `run_failed`, `external_wait`, and
`goal_not_met_yet`. This evaluator is outside the graph.

Task continuity (`agents/task_continuity/`) is optional
(`task_continuity.enabled`). Notes and a searchable history survive
summarization. The tools are added in `_assemble_lead_agent` via
`append_task_continuity_tools`.

### Research

Web research is tools plus a skill:

- `web_search` and `web_fetch` are config entries whose `use:` points at a
  community provider. The example config defaults search to DuckDuckGo
  (`deerflow.community.ddg_search.tools:web_search_tool`) and fetch to Jina
  (`deerflow.community.jina_ai.tools:web_fetch_tool`). Commented alternatives
  include Tavily, Serper, Exa, Firecrawl, InfoQuest, Brave, SearXNG, and
  others (`config.example.yaml`).
- `skills/public/deep-research/SKILL.md` is a methodology the lead loads. It
  is not a researcher node.
- Knowledge tools (`knowledge` group) are registered only when
  `knowledge_base.enabled` is true (`tools/tools.py`). RAGFlow and LightRAG
  ship as community tools and as extension examples.
- Citations are a prompt rule: `[citation:Title](URL)` plus an optional
  `## Sources` list (`SYSTEM_PROMPT_TEMPLATE` in `lead_agent/prompt.py`).

### Coding and execution

File and shell work go through the sandbox, under virtual paths the prompt
hard-codes:

- `/mnt/user-data/uploads`
- `/mnt/user-data/workspace` (default working directory)
- `/mnt/user-data/outputs` (deliverables)

Tools in the example config: `ls`, `read_file`, `glob`, `grep`, `write_file`,
`str_replace`, `bash` (`deerflow.sandbox.tools`). `LocalSandboxProvider` does
not expose host bash; bash is allowed only when the configured provider is an
isolated one (`sandbox/security.py`, `is_host_bash_allowed`). The default
`sandbox.use` is `deerflow.sandbox.local:LocalSandboxProvider`
(`config.example.yaml`). Isolated providers implemented under
`deerflow/community/` include AIO (Docker), BoxLite, boxd, E2B, OpenSandbox,
and veFaaS (`config/sandbox_config.py`).

`SandboxProvider.acquire/get/release` and `Sandbox.execute_command/read_file/write_file/list_dir`
are the abstractions (`sandbox/sandbox.py`, `sandbox/sandbox_provider.py`).
`get_sandbox_provider()` resolves `config.sandbox.use` to a class. Subagents
that run in the shared sandbox carry a lease owner id so the provider can
stop only that child's processes (`subagents/AGENTS.md`).

ACP agents (`config.acp_agents`, `deerflow/tools` ACP launcher) are an
optional way to delegate to an external coding agent that speaks the Agent
Client Protocol. The stock `codex` CLI does not; an adapter is required
(`tools/AGENTS.md`).

### Reporting

The lead's final assistant message is the report. Deliverables are files
copied to `/mnt/user-data/outputs` and handed to the UI with `present_files`
(`deerflow.tools.builtins`). There is no reporter node.

Media and document skills are packages under `skills/public/`, loaded on
demand: `podcast-generation` (script JSON plus `scripts/generate.py` for
TTS), `ppt-generation`, `newsletter-generation`, `image-generation`,
`video-generation`, `music-generation`, `data-analysis`,
`chart-visualization`, and others. Podcast TTS is a skill script, not a core
service.

### Subagents

`task` starts one in-memory subagent and waits
(`tools/builtins/task_tool.py`, `subagents/executor.py`). `batch_task` writes
durable rows that a lease-based worker executes, in the Gateway or in a
separate process (`subagents/batch_service.py`).

Built-ins (`subagents/builtins/__init__.py`):

| Name | Role | Tools |
| --- | --- | --- |
| `general-purpose` | Bounded exploration or action when delegation is actually cheaper than doing it on the lead. Max 150 turns. | Inherits the parent tool list except `task`, `ask_clarification`, `present_files`. |
| `bash` | Shell-heavy work whose logs would swamp the lead. Max 60 turns. | `bash`, `ls`, `read_file`, `write_file`, `str_replace` only. |

Resolution order for further types: built-in, then `config.yaml`
`custom_agents`, then enabled admin-managed definitions, then per-agent
overrides (`subagents/registry.py`). Overrides copy; they must not mutate
`BUILTIN_SUBAGENTS`.

A child does not see the parent's messages. It receives the parent's
identity, the user's skill storage, the knowledge scope, and a deep copy of
the upload list. Thinking settings do not inherit. The child graph is another
`create_agent` with `checkpointer=False` unless checkpoint history was
explicitly opted in (`executor.py`). Acceptance is decided in
`acceptance_checks.py` against recorded tool results. The child's own report
cannot mark a criterion met. Receipts (`verification`) are a second,
advisory check that citations in the report match tool evidence.

The prompt's delegation policy tells the lead to call `task` only when
parallelism, a specialist, or context isolation outweighs the startup cost
(`subagents/AGENTS.md`). `SubagentLimitMiddleware` enforces the numeric caps.

### Human-in-the-loop

| Gate | Mechanism | Where |
| --- | --- | --- |
| Clarification | `ask_clarification` ends the graph (`Command(goto=END)`). The next user message is a new run on the same thread. Disabled for non-interactive runs (schedules, some channels); the middleware then returns an unattended-risk tool result instead of stopping. | `clarification_middleware.py`, `agents/interaction_policy.py` |
| Tool approval | `interrupt()` pauses before the bound tool runs. The client resumes with approve or reject. Unknown tool names in `hitl_approval.tools` are warned and ignored. | `approvals/middleware.py`, `gateway/hitl_approval.py` |
| Queue and steer | Extra user input can be admitted mid-run. `RunInputMiddleware` decides whether to continue after the current step. | `runtime/runs/input_control.py`, `run_input_middleware.py` |
| Scheduled tasks | `create`, `update`, `pause`, and `resume` are performed by the authenticated host capability, and a saved schedule then runs on its own. Only `action="trial"` does not dispatch: `_trial` returns `requires_user_action="run_once_now"` and the owner starts that one run from the card or `/workspace/scheduled-tasks`. Natural-language confirmation is not an allowlist. | `tools/scheduled_tasks.py`, `app/gateway/scheduled_task_access.py` |
| Goals | The user (or a route) sets the objective. The evaluator may continue without a new user message until the budget or a `needs_user_input` blocker stops it. | `runtime/goal.py`, `contracts/thread_goal_contract.json` |

## 8. Tools: how they are bound

`get_available_tools` (`deerflow/tools/tools.py`) assembles the list:

1. Entries in `config.tools` whose `use:` import path resolves to a LangChain
   `BaseTool`. `groups` filters by `tool.group`. Host-bash tools are dropped
   when the sandbox is local. The `knowledge` group is dropped unless
   `knowledge_base.enabled`. Scheduler tools and the conversation reader are
   not taken from YAML; they are added only when the worker installed a
   capability on this run.
2. Built-ins always considered: `present_files`, `present_shared_artifact`,
   `ask_clarification`, `review_skill_package`. Plus `list_uploaded_files`,
   background-task tools when the MCP task runtime is up, and
   `schedule_task` or `stop_scheduled_task` when a scheduler capability is
   present.
3. `task` when `subagent_enabled` is true. The request flag cannot widen a
   custom agent's `allowed_subagents`. An explicit empty list is a hard deny.
4. MCP tools from the process cache (`deerflow/mcp/`, initialized at startup
   via `langchain-mcp-adapters`). Personal servers, OAuth, and a durable
   task runtime live under `deerflow/mcp/`.
5. Extension tools, when the loaded extensions contribute any.

`_assemble_lead_agent` then adds, subject to authorization:

- `setup_agent` (bootstrap) or `update_agent` (named agent, not a webhook).
- `describe_skill` when deferred skill discovery is on.
- Memory tools when `memory.mode == "tool"` and memory is enabled.
- Project document tools (`list_project_documents`, `read_project_document`)
  only when the run carries the project pin.
- Task-continuity tools when that feature is enabled.

`apply_tool_authorization` is a hard filter. Denied tools never reach the
model schema. `assemble_deferred_tools` hides the rest behind `tool_search`
when `tool_search.enabled` is true: the model sees `tool_search` plus a
small eager set, and a promotion lasts for the current catalog hash and
turn (`DeferredToolFilterMiddleware`). Skill `allowed-tools` is exported
metadata only. It does not filter the tool list (`agents/AGENTS.md`).

Subagent and bootstrap assembly each get a narrower list than the lead
(`tools/AGENTS.md`).

## 9. Models and prompts

`create_chat_model` (`deerflow/models/factory.py`) is the only construction
path. The lead, titles, summarization, subagents, and the Gateway probe all
use it. A profile in `config.yaml` `models:` names a class (`use:`), for
example `PatchedChatOpenAI`, `PatchedChatDeepSeek`, `VllmChatModel`,
`MindIEChatModel`, plus Claude and Codex adapters under `deerflow/models/`.
Metadata fields (`supports_thinking`, `supports_vision`, `reasoning`,
`context_window`, `pricing`) are stripped before the provider constructor.

Resolution order for the lead model: request `model_name` / `model`, then
the custom agent's `model`, then the first configured model. An explicit
user selection is authorized as given and is not silently replaced; an
implicit selection that fails `model:use` falls back to the first allowed
model (`lead_agent/agent.py`). Reasoning is normalized by
`models/reasoning.py`: a model that requires thinking turns the flag back
on, an unsupported model turns it off, and a restricted effort vocabulary
is mapped onto the provider's own.

Request admission (`models/request_admission.py`) is a process-wide FIFO
permit around provider calls. With admission on, provider-level retries are
collapsed so a retry re-enters the gate once. Managed shared models (admin
catalog, encrypted on disk under the runtime home) are merged into
`get_app_config()` after YAML profiles; a YAML name wins
(`config/managed_models.py`).

The system prompt is one Python string, `SYSTEM_PROMPT_TEMPLATE` in
`lead_agent/prompt.py`, rendered by `apply_prompt_template`. It is not a
directory of template files. Sections include role, SOUL, thinking style,
clarification rules, the skill index, memory-tool instructions, deferred-tool
instructions, subagent rules, the virtual working directory, citation rules,
and language rules. `config.yaml` `lead_prompt_overlay` is literal operator
text prepended or appended. It is not format-string-templated and cannot be
overridden by run context (`config/AGENTS.md`).

Trust split, applied throughout the prompt and the middlewares: framework
rules stay in the system message. User text, SOUL, project instructions,
memory, and client hints are sanitized human-message data. The locale
preference is request-only human data, so the static system prompt can be
prefix-cached.

Skills are discovered from `skills/public` and per-user custom storage.
`SKILL.md` frontmatter supplies `name` and `description`. Deferred discovery
(`skills.deferred_discovery`) puts names in the prompt and loads the body
through `describe_skill` or a `/skill` slash command. The enabled-skill list
is cached per config and user, and a sibling process invalidates it through
a reset marker next to `extensions_config.json` (`prompt.py`).

## 10. Configuration

`AppConfig` (`deerflow/config/app_config.py`) is the typed view of
`config.yaml`. `get_app_config()` reloads when the file path or content
signature changes. Async request paths read it in a worker thread. A failed
reload keeps the last good revision. `$NAME` values are substituted once at
load, from the environment.

`extensions_config.json` holds MCP server definitions and skill enablement.
The Gateway may write it. `plugins:` and declarative middlewares stay in
`config.yaml` because loading them imports code with Gateway privileges
(`config/AGENTS.md`).

Startup-only fields are listed in `config/reload_boundary.py` and do not
apply until process restart. Checkpoint channel mode, the MCP task runtime,
and the plugin list are in that category. The credentials key
(`DEER_FLOW_CREDENTIALS_KEY`) comes from the environment only.

`config.example.yaml` is the field reference. `backend/docs/CONFIGURATION.md`
is the operator guide. This document does not restate every field.

## 11. Memory, persistence, checkpointing

Four different stores are easy to confuse:

| Store | What it holds | Backends | Code |
| --- | --- | --- | --- |
| Checkpointer | LangGraph thread state (messages and the fields in §5). | memory, SQLite, Postgres. Selected from `database.backend`, with an optional `checkpointer:` override. | `runtime/checkpointer/provider.py` |
| Checkpoint history cache | Read cache in front of checkpoint history. | memory or Redis. Redis is not available on the sync TUI/embedded path. | `runtime/checkpoint_cache/` |
| SQL persistence | Runs, threads, users, scheduled tasks, MCP task rows, subagent batches, leases, projects, documents. | SQLite or Postgres (and an in-memory engine for tests). | `deerflow/persistence/` |
| Run events | Append-only journal of a run (steps, usage, evidence). | memory, JSONL (single process), or SQL (`run_events.backend: db` for multi-worker). | `runtime/events/`, `runtime/journal.py` |
| Stream bridge | Live SSE buffer so a client can reconnect. | memory or Redis. | `runtime/stream_bridge/` |
| Memory | Long-term facts and summaries, outside the checkpoint. | `deermem` (default, local markdown), `mem0`, `openviking`, `honcho`, `noop`. | `agents/memory/` |
| Blobs | Content-addressed bytes (viewed images, large artifacts). | `blob_storage` config. | `deerflow/storage/` |
| Files | Per-thread workspace, uploads, outputs, under the runtime home. | Local filesystem, bind-mounted into sandboxes. | `config/paths.py` |

DeerMem extracts facts asynchronously and injects them through
`DynamicContextMiddleware` or memory tools, depending on `memory.mode`.
Checkpoint messages are not rewritten when memory is captured
(`agents/memory/AGENTS.md`). The default `manager_class` is `deermem`
(`config/memory_config.py`).

`RunJournal` is touched only on the loop that owns it. A recorder failure
fails open and must not delay tool state (`runtime/AGENTS.md`). The event
store is the durable evidence a postmortem can read after the stream buffer
is gone. Contracts for the public event vocabulary live in
`contracts/run_event_stream_contract.json` and must change together with
`deerflow/constants.py`.

## 12. API surface and the frontend contract

`create_app()` in `backend/app/gateway/app.py` mounts routers for models,
features, console, admin users, capabilities, MCP and personal MCP, MCP
tasks, coordination, subagent batches, memory, skills, integrations,
knowledge, artifacts, browser, uploads, search, threads, shares, thread
activity, scheduled tasks, custom agents, projects and project documents,
trash, subagents, suggestions, input polish, voice input, channel
connections, channels, assistants compatibility, plugins, auth, preferences,
feedback, thread runs, and runs. GitHub webhooks are included when that
channel is configured. The human-readable list is `backend/docs/API.md`; the
live list is the OpenAPI schema at `/docs`.

LangGraph-compatible routes (`/api/threads/{id}/runs`, `/api/runs/*`,
stream, state, join) are what the frontend SDK calls. Nginx exposes them
under `/api/langgraph/` and rewrites the prefix away
(`docker/nginx/nginx.conf`).

The frontend (`frontend/src/core/threads/hooks.ts`, `useThreadStream`) uses
`@langchain/langgraph-sdk`. Every SDK client sends the Gateway session via
`withGatewaySession`, because the SDK's fetch defaults to same-origin
credentials and a direct Gateway URL would otherwise drop the cookie.
`ThreadState.artifacts` is the artifact list; session storage holds panel
UI state only (`frontend/src/AGENTS.md`). Routes under `frontend/src/app/`
cover the workspace chats, agents, projects, scheduled tasks, trash, usage,
capabilities, shares, and the docs site.

Shared JSON contracts in `contracts/` are the explicit frontend/backend
boundary for run events, thread goals, subagent status, slash skills,
knowledge sources, and scheduled-task errors. Message identity is the
LangChain message id, not the provider tool-call id, because providers reuse
`call_0` (`frontend/src/AGENTS.md`, `thread_state.py` delegation key).

Other entry points that call the same harness:

- IM channels in `backend/app/channels/` (`ChannelManager` builds run
  parameters, including `channel_name`).
- Scheduled occurrences (`app/scheduler/`, `deerflow/scheduler/`).
- GitHub webhook triggers (`app/gateway/github/`).
- Embedded `DeerFlowClient` and the TUI.

Trace correlation is a `ContextVar` (`deerflow/trace_context.py`), surfaced
as `X-Trace-Id`. It is not the Langfuse trace id and not the run id. Tracing
callbacks (LangSmith, Langfuse, Monocle) are attached at the graph root in
`_assemble_lead_agent` via `build_tracing_callbacks`
(`deerflow/tracing/factory.py`).

## 13. Extension points, coupling, and what self-modification can reach

### Easy to change without touching the loop

- **Skills.** A directory with `SKILL.md` and optional scripts. The lead
  learns them from the index and loads the body on demand. This is how
  research methodology, podcast TTS, slides, and charts ship.
- **`config.yaml` tools and models.** A new search provider or chat model is
  a `use:` import path plus settings. Community providers live in
  `deerflow/community/<name>/` and follow the rules in
  `community/AGENTS.md`.
- **Sandbox provider.** Swap `sandbox.use` for another `SandboxProvider`.
- **Memory backend.** `memory.manager_class` selects `deermem`, `mem0`,
  `openviking`, `honcho`, `noop`, or a dotted `MemoryManager` subclass.
- **Custom agents.** SOUL, tool groups, skill allowlist, model. Edited
  through the agents API or, on trusted surfaces, `update_agent`.
- **Prompt overlay.** Operator text around the system prompt.
- **IM channels.** New modules under `backend/app/channels/`. They enter
  through the Gateway, not through the graph.
- **Extensions.** `plugins:` entries. The contract in
  `backend/packages/extension-api/` can contribute middleware (with a
  declared placement), tools, Gateway routers, knowledge providers, and
  observers (`on_agent_assembled` and others). Examples that matter for a
  self-improvement design:
  - `examples/deerflow-extension-skill-evolution/` — propose, evaluate
    recorded cases, commit, roll back a skill. The host
    `SkillMutationService` owns storage, scanning, and authorization. The
    extension only adds the policy "commit when a recorded case shows a
    fix".
  - `examples/deerflow-extension-run-postmortem/` — read one sealed run's
    event evidence and emit a verdict, anomalies, and a timeline.
  - `examples/deerflow-extension-agent-teams/` — multi-agent teams on top
    of the host, with their own SQLite/Postgres persistence.

`skill_manage` can already rewrite skills when `skill_evolution.enabled`.
That is the in-product self-modification path. It writes skill files, not
the harness.

### Hard to change, or load-bearing

- **The graph is `create_agent`.** Inserting a planner node, a researcher
  node, or a critic node means either a new middleware hook or a new graph
  factory. The lead factory's return type is a compiled graph because
  LangGraph Server and the worker unwrap it (`_agent_graph` in
  `runtime/runs/worker.py`). Replacing that shape touches the worker, the
  checkpointer, stream modes, and the frontend SDK.
- **Middleware order.** Input sanitization must stay the outermost model
  wrapper. Receipts must wrap authorization. Summarization must run after
  durable context has captured delegations and skills. `after_model` is
  reverse order. A new middleware in the wrong place changes security or
  compaction, and unit tests of one middleware will not show it.
- **`ThreadState` reducers.** Several fields exist specifically because a
  plain overwrite is wrong (sandbox id conflicts, terminal delegation
  status, goal survival, message delta parity). Checkpoint mode is frozen
  at process start; mixing full and delta tuples is rejected.
- **The harness/Gateway split.** `deerflow` cannot import `app`. A feature
  that needs a route and a tool must pass a server-installed capability
  into the run context. Tools do not call Gateway routers.
- **Trust model.** User-controlled text must not be interpolated into the
  system prompt. Server-owned context keys are stripped at admission.
  Authorization identity is not read back from persisted messages.
- **Extensions are trusted process code.** They load once at startup from
  `plugins:` and run with Gateway privileges. There is no online API to
  add a plugin, and a change needs a restart (`extensions/AGENTS.md`).
  An agent that can edit `config.yaml` or install a package is an agent
  that can run code as the Gateway. The sandbox does not contain the
  harness.
- **`update_agent` / `setup_agent`** persist SOUL and agent config. They do
  not edit `deerflow/` source. Webhook runs cannot call `update_agent`.
- **Recursion budget.** `recursion_limit` counts graph nodes, including
  every middleware hook. Adding middleware shrinks the number of model
  turns a subagent's `max_turns` can buy unless `turn_budget.py` is kept
  in step.

### What exists today that a self-evaluating loop could use

These are hooks and records, not a closed improvement loop:

| Mechanism | What it actually judges | Limit |
| --- | --- | --- |
| Goal evaluator (`runtime/goal.py`) | Whether the conversation satisfied a natural-language objective. | LLM verdict. Can continue the same thread. Does not score code changes. |
| Subagent acceptance checks (`subagents/acceptance_checks.py`) | Deterministic checks over recorded tool results (file exists, tests ran, citation present). | The lead writes the criteria. Unverified is the safe default. |
| Tool receipts (`verification`) | Hashes and citation checks on tool results the model claims to have used. | Advisory. Rendered into context only in configured modes. |
| Run journal and event store | Ordered, attributable record of the run, including usage and evidence receipts. | A recorder failure fails open. JSONL is single-process. |
| Assembly descriptor | Hashes of the prompt, tool schemas, and middleware list for the graph that actually ran. Emitted only when an observer or capture is registered. | Describes the build. Does not compare two builds. |
| Tracing | LangSmith, Langfuse, or Monocle callbacks on the graph root. `X-Trace-Id` for logs. | Operator observability. Off unless configured. |
| Tests | `make test` and `make test-blocking-io` in `backend/` (offline, no API key). Frontend `pnpm test` / Playwright. Skill script tests in `tests/skills/`. Benchmarks in `backend/scripts/benchmark/`. | CI gates for humans. The running agent does not invoke them on the harness. |
| Skill-evolution extension | Recorded regression cases against two skill bundles, then a host commit. | Opt-in plugin. Scope is skill files, not the core graph. |
| Run-postmortem extension | Anomalies on one sealed run (failure, guardrail, incomplete delivery, unfinished subagent). | Reads evidence. Does not change the next run. |
| Feedback route | `app/gateway/routers/feedback.py`. | A user signal the product stores. Not wired into the agent loop as a reward. |

The agent can write and run code inside the sandbox workspace. That
workspace is thread data. It is not the checkout that serves the next
request. A self-modifying harness would have to cross the sandbox boundary,
the `plugins:` startup trust boundary, and the "skills are data, the graph
is code" split on purpose. None of those crossings exist as a supported
loop today.

## 14. Directory map

| Path | One-line description |
| --- | --- |
| `README.md` | Product overview, 2.0 vs 1.x, and the guide index. |
| `AGENTS.md` | Repo map, ports, and the rule that core is for the loop, memory, compaction, and auth. |
| `config.example.yaml` | Annotated operator config for models, tools, sandbox, memory, database. |
| `langgraph.json` | Studio/SDK graph entry: `deerflow.agents:make_lead_agent`. |
| `Makefile` | `setup`, `dev`, `docker-start`, `test`, `check-agent-guidance`. |
| `docker/docker-compose.yaml` | nginx, frontend, gateway, provisioner, redis. |
| `docker/nginx/nginx.conf` | Port 2026, `/api/langgraph/` rewrite, `/api/*` proxy. |
| `contracts/` | Shared JSON contracts (events, goals, subagent status, skills). |
| `skills/public/` | Committed skills (deep research, podcast, slides, data analysis, …). |
| `examples/` | Extension packages, including skill evolution and run postmortem. |
| `backend/app/gateway/app.py` | FastAPI application and router mounting. |
| `backend/app/gateway/routers/thread_runs.py`, `runs.py` | LangGraph-compatible run and stream routes. |
| `backend/app/channels/` | IM channel adapters and the channel manager. |
| `backend/packages/harness/deerflow/agents/lead_agent/agent.py` | `make_lead_agent`, `assemble_lead_agent`, `build_middlewares`. |
| `backend/packages/harness/deerflow/agents/lead_agent/prompt.py` | `SYSTEM_PROMPT_TEMPLATE` and `apply_prompt_template`. |
| `backend/packages/harness/deerflow/agents/thread_state.py` | `ThreadState`, reducers, delta message channel. |
| `backend/packages/harness/deerflow/agents/factory.py` | SDK `create_deerflow_agent` (plain arguments). |
| `backend/packages/harness/deerflow/agents/goal_state.py` | `GoalState` and `GoalOutcomeState` shapes. |
| `backend/packages/harness/deerflow/agents/middlewares/` | The chain in §6. One module per middleware. |
| `backend/packages/harness/deerflow/agents/memory/` | `MemoryManager` and DeerMem, Mem0, OpenViking, Honcho, noop. |
| `backend/packages/harness/deerflow/agents/task_continuity/` | Notes and history that survive compaction. |
| `backend/packages/harness/deerflow/subagents/executor.py` | Builds and runs one child `create_agent` graph. |
| `backend/packages/harness/deerflow/subagents/builtins/` | `general-purpose` and `bash` subagent configs. |
| `backend/packages/harness/deerflow/subagents/acceptance_checks.py` | Deterministic checks of a child's tool evidence. |
| `backend/packages/harness/deerflow/subagents/batch_service.py` | Lease-based durable `batch_task` execution. |
| `backend/packages/harness/deerflow/subagents/turn_budget.py` | Maps `max_turns` onto LangGraph `recursion_limit`. |
| `backend/packages/harness/deerflow/tools/tools.py` | `get_available_tools`. |
| `backend/packages/harness/deerflow/tools/builtins/task_tool.py` | The `task` tool that invokes `SubagentExecutor`. |
| `backend/packages/harness/deerflow/sandbox/` | Provider interface, local provider, file and bash tools. |
| `backend/packages/harness/deerflow/community/` | Optional search, fetch, knowledge, and sandbox providers. |
| `backend/packages/harness/deerflow/mcp/` | MCP client, OAuth, personal servers, durable MCP tasks. |
| `backend/packages/harness/deerflow/models/factory.py` | `create_chat_model` and thinking-payload merge. |
| `backend/packages/harness/deerflow/models/reasoning.py` | Per-model reasoning capability contract. |
| `backend/packages/harness/deerflow/config/app_config.py` | `AppConfig` and `get_app_config()`. |
| `backend/packages/harness/deerflow/runtime/runs/worker.py` | Run execution, `astream`, interrupt and terminal commit. |
| `backend/packages/harness/deerflow/runtime/runs/manager.py` | Run ownership, leases, one writer per thread. |
| `backend/packages/harness/deerflow/runtime/checkpointer/` | memory / SQLite / Postgres savers. |
| `backend/packages/harness/deerflow/runtime/goal.py` | Post-run goal evaluation and continuation. |
| `backend/packages/harness/deerflow/runtime/journal.py` | Per-run evidence journal. |
| `backend/packages/harness/deerflow/runtime/stream_bridge/` | Live SSE buffer (memory or Redis). |
| `backend/packages/harness/deerflow/persistence/` | SQL models and repositories. |
| `backend/packages/harness/deerflow/extensions/` | Plugin loading, middleware composition, observers. |
| `backend/packages/harness/deerflow/tracing/` | LangSmith, Langfuse, Monocle callbacks. |
| `backend/packages/harness/deerflow/client.py` | Embedded client with Gateway-compatible schemas. |
| `backend/packages/extension-api/` | Public types extensions are allowed to import. |
| `backend/tests/` | Offline pytest suite for the harness and Gateway. |
| `backend/scripts/benchmark/` | Opt-in benchmarks (memory, sandbox, goal stop, context). |
| `frontend/src/app/` | Next.js routes (workspace, share, docs, login). |
| `frontend/src/core/threads/hooks.ts` | `useThreadStream` and thread identity. |
| `frontend/src/components/workspace/` | Chat, artifacts, plan/todo UI, browser view. |
| `docs/guide/` | Operator guides (config, sandbox, memory, subagents, deployment). |
| `backend/docs/ARCHITECTURE.md` | Older backend overview. Middleware section is stale; use this file for the current chain. |

## 15. Short reading of the whole system

A request becomes a run. The Gateway authenticates it, pins server-owned
context, and hands it to a worker. The worker compiles one lead agent: a
LangChain `create_agent` graph whose system prompt, tools, and middleware
were chosen from `config.yaml`, the optional custom-agent record, and the
skills on disk. The graph loops `model` then `tools` until the model stops,
a clarification ends the turn, or a tool approval interrupts. Tools either
touch the sandbox, call a search/fetch/MCP provider, or start a subagent
that is the same kind of graph with a shorter prompt and a tighter tool
list. Checkpoints remember the thread. A goal evaluator may start another
run. The UI is a LangGraph SDK client behind Nginx. Almost every product
behavior (research, slides, podcasts, todos, memory) is a skill, a tool, or
a middleware on that single loop, which is why replacing the loop and
keeping those behaviors are different sizes of change.
