# Architecture: pi-crew

**Package:** `pi-crew` v0.5.5 | **Author:** baphuongna

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `team` (28+ actions), `Agent`/`crew_agent`, `get_subagent_result`, `steer_subagent` — registered via `pi.registerTool()` with optional Claude-style aliases |
| **Commands** | `/teams`, `/team-*` (20+ commands: run, status, summary, events, artifacts, cancel, resume, etc.), `/skill-list`, `/skill-create` |
| **Lifecycle hooks** | `session_start` (init subsystems, scheduler, notifier, widget, powerbar, crash recovery, orphan cleanup, heartbeat), `session_before_switch` (deactivate delivery, stop subagents, create snapshot), `session_shutdown` (abort foreground, stop heartbeat, dispose metrics), `tool_call` (permission gate for destructive actions), `resources_discover` (inject skill paths) |
| **Cross-extension RPC** | `Symbol.for("pi-crew:registry")` — global singleton for inter-extension communication |
| **Event bus** | Internal event bus for UI updates and subsystem coordination |

## Logging

- **Event log** — Append-only JSONL at `<crewRoot>/state/runs/{runId}/events.jsonl` with sequence tracking and rotation
- **Metric sinks** — File-based metric registry (Counter/Gauge/Histogram) written to disk
- **Observability** — Optional `OTLPExporter` (HTTP) and `PrometheusExporter` for production-grade telemetry
- **Heartbeat gradient** — State-based heartbeat status for agent health
- **No console logging** — All logging goes through structured event/metric pipelines

## UI / Rendering

| Component | Location | Details |
|-----------|----------|---------|
| **Crew Widget** | `src/ui/crew-widget.ts` | Compact active-runs-only above-editor widget |
| **Run Dashboard** | `src/ui/run-dashboard.ts` | Full-screen multi-pane dashboard with agents, progress, health, metrics, mailbox |
| **Live Run Sidebar** | `src/ui/live-run-sidebar.ts` | Sidebar overlay for active run monitoring |
| **Transcript Viewer** | `src/ui/transcript-viewer.ts` | File-backed scrollable transcript display |
| **Interactive Overlays** | `src/ui/overlays/` | Agent picker, confirmation dialog, mailbox compose/detail |
| **Powerbar Publisher** | `src/ui/powerbar-publisher.ts` | Optional Pi powerbar integration |
| **Render Coalescer** | `src/ui/render-coalescer.ts` | Debounced render scheduling with 160ms live refresh |
| **Heartbeat Aggregator** | `src/ui/heartbeat-aggregator.ts` | Summarize heartbeats for health display |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** (default) — Spawns real `pi` child processes per task via `child-pi.ts`. Windows-safe spawning with post-exit stdio guards.
- **In-process SDK** (`live-session`, experimental) — In-process execution via `createAgentSession()` SDK, managed by `live-agent-manager.ts`
- **Scaffold mode** — Dry-run: renders prompts without executing

### Communication
- **JSONL streaming** — Child `pi` processes use `--mode json` and stream JSONL events (tool executions, messages)
- **Stdio parsing** — `child-pi.ts` reads stdout, parses JSON lines, tracks usage/progress/model
- **Pool management** — `child-pi-pool.ts` reuses child processes for efficiency

### Lifecycle
- `task-graph.ts` + `task-graph-scheduler.ts` — DAG-based dependency management
- `team-runner.ts` — Drives workflow: resolve ready set → apply concurrency → run batch → merge results monotonically
- `task-runner.ts` — Prepares workspace, renders prompt, resolves model, launches worker
- `foreground-control.ts` + `foreground-watchdog.ts` — Foreground run health monitoring
- `heartbeat-watcher.ts` — Polls manifest state for stale workers with gradient states
- `cancellation.ts` + `cancellation-token.ts` — Cooperative cancellation across workers
- `budget-tracker.ts` — Turn/token budget enforcement
- `parent-guard.ts` — Depth guard (default max depth: 2)
- `retry-executor.ts` + `retry-runner.ts` — Retry with backoff
- `delivery-coordinator.ts` — Async notification delivery with session binding
- `overflow-recovery.ts` — State machine for broken runs

### Artifacts
- **Manifest** — `<crewRoot>/state/runs/{runId}/manifest.json` (metadata, status, artifacts)
- **Tasks** — `<crewRoot>/state/runs/{runId}/tasks.json` (task graph with per-task status)
- **Events** — `<crewRoot>/state/runs/{runId}/events.jsonl` (append-only event log)
- **Per-agent state** — `<crewRoot>/state/runs/{runId}/agents/{taskId}/` (status, events, output log)
- **Artifacts** — `<crewRoot>/artifacts/{runId}/` (goal.md, prompts, results, logs, transcripts, progress.md, summary.md)
- **Async marker** — `async.started` + `async.pid` for background runs
- **Locks** — File-level locking via `withRunLock` for concurrent access safety

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Project settings | `<crewRoot>/config.json` | 3-layer (runtime mode, limits, observability, reliability, autonomous) |
| Builtin agents/teams | Package `agents/`, `teams/`, `workflows/`, `skills/` | 10 agents, 6 teams, 8 workflows, 35 skills |
| User overrides | `~/.pi/agent/agents/`, `~/.pi/agent/teams/` | Override builtin by name |
| Project overrides | `.crew/agents/`, `.crew/teams/`, `.pi/teams/` | Can add new names but cannot shadow builtin/user |
| Crew Root | `<repoRoot>/.pi/teams/` or `<repoRoot>/.crew/` | Auto-resolved: prefers `.pi/teams/` if exists, else `.crew/` |
| Global fallback | `~/.pi/agent/extensions/pi-crew/` | Fallback when no repo root found |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Run state | `<crewRoot>/state/runs/{runId}/` on disk | ✅ Yes |
| Event log | `<crewRoot>/state/runs/{runId}/events.jsonl` | ✅ Yes |
| Artifacts | `<crewRoot>/artifacts/{runId}/` | ✅ Yes |
| Async background runs | `async.started` + `async.pid` marker files | ✅ Yes |
| Active run index | Binary index in `active-run-registry.ts` | ❌ No (reconstructed on session_start via crash recovery) |
| In-memory run cache | `run-cache.ts` | ❌ No |
| Checkpoints | File-based in checkpoint store | ✅ Yes |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Worker timeout | `HeartbeatWatcher` detects stale workers via manifest polling; gradient states (active → stale → dead) |
| Worker crash | `overflow-recovery.ts` state machine handles broken/dangling runs |
| Cost limit exceeded | `budget-tracker.ts` graceful shutdown before next review cycle |
| Task failure | `retry-executor.ts` + `retry-runner.ts` with backoff |
| Deadletter | Tasks exhausting retries routed to deadletter state |
| Depth violation | `parent-guard.ts` rejects spawning beyond max depth (default 2) |
| Permission gate | `tool_call` hook blocks destructive actions unless `confirm=true` |
| Foreground watchdog | Monitors run health, aborts if unresponsive |
| Async run reconciliation | Stale background runs cleaned up on session start (crash recovery) |
| State invariants | Post-hoc validation layer checks session, worker, contract, cost, reservation, and causality invariants |