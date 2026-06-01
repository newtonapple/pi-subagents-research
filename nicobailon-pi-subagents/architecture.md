# Architecture: nicobailon-pi-subagents

**Package:** `pi-subagents` v0.26.0 | **Author:** Nico Bailon

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool** | `subagent(...)` — single, parallel, chain, management (list/get/create/update/delete), control (status/interrupt/resume), diagnostics (doctor) via `pi.registerTool()` |
| **Commands** | `/run`, `/chain`, `/parallel`, `/run-chain`, `/subagents-doctor` via `pi.registerCommand()` |
| **Lifecycle hooks** | Session start/shutdown for artifact cleanup, async watchers; event handlers for intercom bridge |
| **Skills** | `skills/pi-subagents/SKILL.md` — auto-loaded via `pi.skills` in package.json |
| **Prompts** | `prompts/*.md` — 8 bundled prompt workflow patterns (parallel-review, review-loop, parallel-research, etc.) |
| **Message renderers** | Custom renderers for subagent results, notifications, and control events |
| **Intercom bridge** | Optional integration with pi-intercom for child↔parent coordination (`contact_supervisor` tool) |

## Logging

- **No dedicated logging module** — Diagnostic info surfaced via `/subagents-doctor` command (runtime paths, discovery, sessions, intercom)
- **Run history** — Session recording via `run-history.ts` (not file-based JSONL)
- **Errors surfaced** — Via tool result `isError`, TUI notifications, and intercom bridge

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Async job widget** | Live widget showing background sessions via `renderWidget()` |
| **Result display** | `renderSubagentResult()` — structured output with expandable sections |
| **Clarification TUI** | Interactive parameter preview/edit before chain execution |
| **Control notices** | Formatted attention/control event notices |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Spawns real `pi` child processes via `pi-spawn.ts`
- **Two spawn contexts**: foreground (blocking) and background (detached async)
- **No in-process execution** — All children are separate processes

### Communication
- **JSON-mode streaming** — Child `pi` processes run with `--mode json -p`, streaming JSONL events
- **Stdout parsing** — `execution.ts` reads and parses JSON lines for tool calls, usage, progress
- **Template variables** — Chain steps use `{task}`, `{previous}`, `{chain_dir}`, `{outputs.name}` resolved before spawn
- **Intercom bridge** — Child agents get `contact_supervisor` tool when pi-intercom is available

### Lifecycle
- `subagent-executor.ts` (~2,500 LOC) — Central engine: validates, resolves agents, spawns, streams, collects
- `chain-execution.ts` — Sequential chain execution with template resolution and parallel step fan-out
- `async-job-tracker.ts` — Tracks running/finished async jobs via polling
- `result-watcher.ts` — File system watcher for async result output files
- `stale-run-reconciler.ts` — Cleans up stale/incomplete async runs
- `completion-guard.ts` — Prevents premature completion
- `long-running-guard.ts` — Detects long-running subagents
- Forked context (`fork-context.ts`) — Branches child from persisted parent session

### Artifacts
- **Output files** — Per-run output files written to configurable path
- **Chain directories** — `{chain_dir}` shared directory for chain artifacts
- **Session logs** — JSONL session logs via `jsonl-writer.ts` (when share/sessionDir is set)
- **Git worktrees** — `worktree.ts` creates isolated git worktrees per parallel task
- **No temp/packet files** — Task briefs sent via CLI args, not temp files

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Global settings | `~/.pi/agent/extensions/subagent/config.json` | Tool name, models, behavior overrides |
| Agent definitions | `.pi/agents/*.md`, `~/.pi/agent/agents/*.md`, `~/.agents/*.md` | YAML frontmatter: model, thinking, tools, skills, context mode |
| Chain definitions | `.pi/chains/*.chain.md`, `.pi/chains/*.chain.json` | Reusable chain step definitions |
| Settings overrides | `subagents.agentOverrides` in user/project settings.json | Per-agent model/disabled override |
| Env vars | `PI_SUBAGENT_*` | Not used; all config via files |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Run history | Session recording via `run-history.ts` | ✅ Yes (in session history) |
| Agent settings | `config.json` at global path | ✅ Yes |
| Chain files | `.chain.md` / `.chain.json` | ✅ Yes |
| Worktree state | Git worktrees (removed on cleanup) | ❌ No |
| Running agents | In-memory async job tracker | ❌ No |
| Pending results | File watcher state | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Agent not found | Error returned with available agents list |
| Worktree creation failure | Error returned, task not executed |
| Model not found | Model fallback chain resolution |
| Timeout | Configurable timeout, soft interrupt, then abort |
| Stale runs | `stale-run-reconciler.ts` cleans up on startup |
| Depth violation | Default max depth 2; configurable |
| Child context filtering | Strips orchestration instructions from inherited history |
| Tool filtering | Child tool results exclude prior subagent tool calls/results |
| Intercom unavailable | Bridge silently disabled, child runs without contact_supervisor |