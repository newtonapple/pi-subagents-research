# Features: pi-coordination

## Core Coordination Features

| Feature | Status | Details |
|---------|--------|---------|
| Plan tool | ✅ | Interview → Scout → Elaborate → Structure (TASK-XX format) |
| Coordinate tool | ✅ | Validate → Dispatch → Workers → Review → Fix → Complete |
| Parallel workers | ✅ | Concurrent execution with configurable count |
| Task dependency graph | ✅ | DAG-based scheduling |
| Review cycles | ✅ | Iterative review-fix loops |
| Supervisor/watcher | ✅ | Nudge at 3min, restart at 5min |
| Discovered tasks | ✅ | Workers can add new tasks mid-run |
| Subtask decomposition | ✅ | TASK-XX.Y subtask creation |
| Integration review | ✅ | Cross-component API contract check |
| Agent-to-agent messaging | ✅ | A2A with read tracking |
| File reservations | ✅ | Prevent concurrent edits |
| Cost limits | ✅ | Graceful shutdown at configurable cost |
| Async mode | ✅ | Fire-and-forget with completion notifications |
| Cost tracking | ✅ | Full cost breakdown per run |

## Plan Tool Features

| Feature | Status | Details |
|---------|--------|---------|
| Interactive Q&A | ✅ | Multi-round interview with 60s timeout |
| Targeted codebase analysis | ✅ | Scout with model per analysis depth |
| Frontier model elaboration | ✅ | ~100K token plan generation, no tools |
| Structured TASK-XX format | ✅ | Validated spec with dependency tracking |
| Execute/Refine/Exit handoff | ✅ | Post-plan interactive menu |

## UI & Dashboard

| Feature | Status | Details |
|---------|--------|---------|
| Full-screen dashboard | ✅ | `/jobs` with pipeline timeline, task queue |
| Mini dashboard | ✅ | Compact widget with active info |
| Live TUI widget | ✅ | Active coordination display |
| Progress document | ✅ | Auto-generated PROGRESS.md |
| Coordination log | ✅ | Comprehensive markdown log per session |

## Observability

| Feature | Status | Details |
|---------|--------|---------|
| Event bus | ✅ | File-based JSONL persistence |
| Timing spans | ✅ | Hierarchical timing |
| Decision audit trail | ✅ | Structured capture |
| Causality tracking | ✅ | Cause-effect relationships |
| Error capture | ✅ | Structured error tracking |
| State snapshots | ✅ | Git/file/coordination state at phase boundaries |

## Unique Differentiators

| Feature | Only in pi-coordination? | Why unique |
|---------|-------------------------|-----------|
| **Dependency graph** | Yes | DAG-based task scheduling with automatic parallel dispatch |
| **Discoverable tasks** | Yes | Workers add new tasks mid-run |
| **File reservation system** | Yes | Prevents concurrent edits on same files |
| **Supervisor nudge protocol** | Yes | Monitors workers, sends nudges, auto-restarts stuck workers |
| **Plan → Coordinate two-track** | Yes | Separate design and execution phases |
| **Validation layer** | Yes | Post-hoc and streaming invariant checking |
| **Integration review** | Yes | Cross-component API/contract checking |