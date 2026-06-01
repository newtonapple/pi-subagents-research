# Features: pi-agent-flow

## Core Flow Features

| Feature | Status | Details |
|---------|--------|---------|
| Flow dispatch | ✅ | `flow({ flow: [...] })` multi-agent dispatcher |
| Parallel flows | ✅ | Concurrent execution with configurable max |
| Audit loop (ping-pong) | ✅ | Build → Audit → Rework cycle |
| Cycle detection | ✅ | Prevents recursive flow spawning |
| Context compression | ✅ | 6-stage core-2 sanitization pipeline |
| Model failover | ✅ | Primary + fallback model per flow |

## Flow Modes (7 builtin)

| Agent | Use Case | Complexity (default) |
|-------|----------|----------------------|
| scout | Codebase recon | snap |
| debug | Root cause analysis | simple |
| trace | Quick verbatim reads | snap |
| build | Code implementation | moderate |
| audit | Correctness review | simple |
| ideas | Brainstorming | simple |
| craft | Complex refactors | intricate |

## Tool Optimizations

| Feature | Status | Details |
|---------|--------|---------|
| Root state tools | ✅ | flow, trace, batch_read, ask_user (read-only) |
| Child flow tools | ✅ | batch (full ops), timed_bash, batch_bash_poll, flow (nesting) |
| Batch tool | ✅ | Unified file + bash + web ops |
| Dual batch modes | ✅ | batch_read (read-only) available at all depths |
| Timing classification | ✅ | Bash ops tagged with execution time |

## Execution Features

| Feature | Status | Details |
|---------|--------|---------|
| Complexity-based timeout | ✅ | 5 levels from 120s to 1200s |
| Multi-stage timeout handling | ✅ | Warning → urge → hard → grace → SIGKILL |
| Structured output | ✅ | JSON block extraction from responses |
| Lifecycle hooks | ✅ | 8 hooks (session lifecycle, turns, compaction) |
| Steering hints | ✅ | Dynamic context injection at root state |
| Goal state persistence | ✅ | In-memory goal tracking with session continuity |
| Plugin API | ✅ | Events for third-party extensions |
| Flow continuation | ✅ | Auto-continuation and wakeup hooks |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Scramble/glitch animation | ✅ | Text animation engine for live updates |
| Context token display | ✅ | Live streaming estimates |
| Flow call/result rendering | ✅ | Structured TUI output |
| Notification channel | ✅ | OS notification dispatch |
| Live session state | ✅ | Real-time state management |

## Unique Differentiators

| Feature | Only in pi-agent-flow? | Why unique |
|---------|----------------------|-----------|
| **Ping-pong audit loop** | Yes | Build → Audit → Rework cycle with max cycle control |
| **Complexity-based timeout mapping** | Yes | 5 levels of complexity → timeout + audit loops |
| **Context compression pipeline** | Yes | 6-stage sanitization (core-2) |
| **Scramble/glitch text animation** | Yes | Live text animation engine |
| **Tool optimization by depth** | Yes | Root gets read-only tools, children get full batch |
| **Steering hints system** | Yes | Dynamic context injection at root state only |