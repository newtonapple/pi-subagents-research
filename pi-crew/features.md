# Features: pi-crew

## Core Orchestration Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | Via `crew_agent` tool |
| Parallel spawn | ✅ | Configurable concurrency with semaphore |
| Chain spawn | ✅ | Pipeline and chain runners |
| Background spawn | ✅ | Async runs survive session switches |
| Foreground spawn | ✅ | Blocking execution in main session |
| Team orchestration | ✅ | `team` tool with 28+ actions |
| Workflow pipeline | ✅ | 8 builtin workflows (default, chain, fast-fix, etc.) |
| Task dependency graph | ✅ | DAG-based scheduling via `task-graph.ts` |
| Review cycles | ✅ | Iterative review-fix loops |
| Subtask decomposition | ✅ | Planner agent decides fanout |

## Agent & Team Management

| Feature | Status | Details |
|---------|--------|---------|
| Builtin agents | ✅ | 10 agents (explorer, planner, executor, verifier, etc.) |
| Builtin teams | ✅ | 6 teams with workflow definitions |
| Builtin workflows | ✅ | 8 workflow definitions |
| Builtin skills | ✅ | 35 skills covering debugging, security, orchestration |
| Custom agents | ✅ | Markdown agent files with YAML frontmatter |
| Agent discovery | ✅ | Three-layer merge (builtin → user → project) |
| Model selection per agent | ✅ | Configurable per agent type |
| Thinking level per agent | ✅ | Per-agent reasoning config |
| Tool allow/deny per agent | ✅ | Tool permission gates |

## Execution & Lifecycle

| Feature | Status | Details |
|---------|--------|---------|
| Async background runs | ✅ | Survive session switches |
| Concurrency limits | ✅ | Hard ceilings with defaults |
| Turn limits | ✅ | Budget enforcement per agent |
| Graceful turn shutdown | ✅ | Soft limit warning before abort |
| Session resume | ✅ | Resume from checkpoint |
| Subagent cancellation | ✅ | Coordinated via `/team cancel` |
| Subagent timeout | ✅ | Timeout with graceful handling |
| Progress streaming | ✅ | Real-time JSONL event streaming |
| Deadletter queue | ✅ | Exhausted retries go to deadletter state |
| Heartbeat monitoring | ✅ | Stale worker detection with gradient states |
| Overflow recovery | ✅ | State machine for broken runs |

## State & Persistence

| Feature | Status | Details |
|---------|--------|---------|
| Durable run state | ✅ | Persistent on disk, survives crashes |
| Run history | ✅ | Event log with sequence tracking |
| Blob storage | ✅ | Binary artifact store |
| Decision ledger | ✅ | Historical decisions log |
| Event reconstruction | ✅ | Reconstruct state from event log |
| Run bundle export/import | ✅ | Full run portability |
| Checkpoints | ✅ | File-based resume checkpoints |
| File-level locking | ✅ | Concurrent access safety |

## Observability

| Feature | Status | Details |
|---------|--------|---------|
| Cost tracking | ✅ | Per-run cost metrics |
| Token tracking | ✅ | Input/output token counts |
| Prometheus/OTLP export | ✅ | Optional exporters |
| Metric registry | ✅ | Counter/Gauge/Histogram |
| Heartbeat aggregator | ✅ | Health display summaries |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Live TUI widget | ✅ | Compact active-runs-only widget |
| Full dashboard | ✅ | Multi-pane run dashboard |
| Sidebar overlay | ✅ | Live run sidebar |
| Transcript viewer | ✅ | File-backed transcript viewer |
| Interactive overlays | ✅ | Agent picker, confirm, mailbox compose |
| Status dashboard | ✅ | `/team-dashboard` command |
| Powerbar integration | ✅ | Optional Pi powerbar publisher |

## Unique Differentiators

| Feature | Only in pi-crew? | Why unique |
|---------|-----------------|-----------|
| **Durable state subsystem** | Largely yes | Full state store with lock-based concurrent access, event log with sequence tracking, blob store, decision ledger |
| **Lazy loading architecture** | Yes | Heavy modules imported async with caching (fastest Pi startup of full implementors) |
| **Three-layer config (runtime/limits/observability)** | Yes | Most comprehensive config system |
| **35 builtin skills** | Yes | Covers debugging, security, orchestration, more |
| **6 builtin teams with workflows** | Yes | Pre-defined team formations (default, fast-fix, implementation, review, research, parallel-research) |
| **Overflow recovery state machine** | Yes | Handles broken/dangling runs |
| **Run bundle export/import** | Yes | Full portability of runs |
| **OTLP/Prometheus exporters** | Yes | Production observability |
| **Depth guard (max 2)** | Yes | Prevents recursive nesting