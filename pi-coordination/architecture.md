# Architecture: pi-coordination

**Type:** Standalone (no npm package) | **Author:** badlogic (nicobailon)

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `plan` (prose→TASK-XX), `coordinate` (execute tasks), `coord_output` (fetch artifacts) — registered via `pi.registerTool()` |
| **Commands** | `/jobs` — full-screen coordination dashboard |
| **Coordinator tools** | 9 tools for the coordinator agent: `spawn_workers`, `spawn_from_queue`, `assign_files`, `create_contract`, `check_status`, `broadcast`, `broadcast_deviation`, `escalate_to_user`, `update_progress`, `done`, `get_task_queue_status` |
| **Worker tools** | 4 unified v2 tools: `agent_chat`, `agent_sync`, `agent_work`, `file_reservations` |
| **Hooks** | File reservation enforcement via `hooks/file-reservation.ts`, output format enforcement via `hooks/enforce-json.ts`, `hooks/enforce-scout-format.ts` |
| **Subagent SDK** | `subagent/runner.ts` — spawns isolated pi child processes; `subagent/sdk-runner.ts` — in-process SDK execution |
| **Skill** | `skills/coordination/SKILL.md` |

## Logging

- **Event log** — Append-only JSONL at `coordDir/events.jsonl` via `coordinate/observability/events.ts`
- **Observability spans** — Hierarchical timing spans at `coordinate/observability/spans.ts`
- **Decision audit trail** — Structured decision capture at `coordinate/observability/decisions.ts`
- **Causality tracking** — Cause-effect relationships at `coordinate/observability/causality.ts`
- **Error capture** — Structured error capture at `coordinate/observability/errors.ts`
- **LLM call tracking** — Per-LLM-call records at `coordinate/observability/llm.ts`
- **State snapshots** — Git/file/coordination state at phase boundaries via `coordinate/observability/snapshots.ts`
- **Coordination log** — Comprehensive markdown log generated after each session

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Full-screen dashboard** | `/jobs` command with pipeline timeline, task queue, workers, file reservations, events, cost breakdown; keyboard controls for navigation, restart, abort |
| **Mini dashboard** | Compact widget (`dashboard.ts`) showing active coordination info |
| **Rendering utilities** | Pipeline row, task progress, workers, events, cost breakdown in `render-utils.ts` |
| **PROGRESS.md** | Auto-generated human-readable progress document |
| **Coordination log** | Comprehensive markdown log saved after each session |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** (default) — Workers run as separate `pi` processes (`subagent/runner.ts`)
- **In-process SDK** (`useSDKWorkers: true`) — `subagent/sdk-runner.ts` creates agent sessions in-process via `createAgentSession()`

### Communication
- **Stdout parsing** — `runner.ts` reads child stdout, extracts output from messages
- **SDK mode** — Direct `createAgentSession()` call with prompt injection
- **Subprocess args** — CLI args include session mode, model, tools, extensions

### Lifecycle
- `coordinate/index.ts` — Main orchestration: `coordinate()` validates → coordinator → workers → review → fix → complete
- `coordinate/pipeline.ts` — Phase state machine with per-phase wrappers
- `coordinate/supervisor.ts` — `SupervisorLoop`: monitors workers for inactivity (3min nudge, 5min restart)
- `coordinate/auto-continue.ts` — Smart restart: loads context.md, builds continuation prompt
- `coordinate/checkpoint.ts` — Phase-level snapshots for resume
- `coordinate/task-queue.ts` — Priority-aware (P0-P3), dependency-aware dispatch
- `coordinate/subtasks.ts` — TASK-XX.Y subtask creation and parent blocking
- `coordinate/coordinator-context.ts` — Session-level assignment tracking

### Artifacts
- `coordDir/tasks.json` — Task queue state
- `coordDir/state.json` — Coordination state (contracts, deviations)
- `coordDir/cost.json` — Cost tracking
- `coordDir/events.jsonl` — Event stream
- `coordDir/worker-{id}.json` — Per-worker state
- `coordDir/workers/{taskId}/context.md` — Per-task context for smart restarts
- `coordDir/progress.md` — Human-readable progress
- `coordDir/traces/` — Observability traces

## Configuration

| Source | Details |
|--------|---------|
| Runtime config | `coordinate/runtime-config.json` — models, SDK mode, supervisor settings |
| Agent files | `agents/*.md` — per-agent frontmatter (model, tools, mode) |
| Doc | `docs/workflow-overview.md` |
| Skill | `skills/coordination/SKILL.md` |
| Install | `./install.sh` — symlinks to `~/.pi/agent/extensions/coordination` and `~/.pi/agent/agents/coordination/` |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Task queue | `coordDir/tasks.json` | ✅ Yes |
| Coordination state | `coordDir/state.json` | ✅ Yes |
| Event log | `coordDir/events.jsonl` | ✅ Yes |
| Per-task context | `coordDir/workers/{taskId}/context.md` | ✅ Yes |
| Cost tracking | `coordDir/cost.json` | ✅ Yes |
| Worker state | `coordDir/worker-{id}.json` | ✅ Yes |
| Traces | `coordDir/traces/` | ✅ Yes |
| Phase checkpoints | `checkpoint.ts` in-memory | ❌ No |
| Running agents | In-memory state | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Worker stuck | Supervisor nudges at 3min, restarts at 5min |
| Worker crash | Auto-continue loads context.md, builds continuation prompt |
| Cost limit exceeded | Graceful shutdown before next review cycle ($40 default) |
| Plan validation | Strict TASK-XX format validation; suggests `plan` tool if invalid |
| File reservation conflict | Hooks block `edit`/`write` on reserved files |
| Coordination invariants | Post-hoc and streaming validator checks session, workers, contracts, costs, reservations, causality, phases, resources |
| Async mode failure | Requires `jiti` for detached runner |