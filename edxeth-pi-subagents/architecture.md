# Architecture: edxeth-pi-subagents

**Package:** `pi-subagents` v2.1.1 | **Author:** edxeth

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `subagent` (launch helpers), `subagent_resume` (resume session), `subagent_kill` (stop), `set_tab_title` (tab title) |
| **Child protocol tools** | `subagent_done` (child signals completion), `caller_ping` (child sends message to parent) |
| **Lifecycle hooks** | `session_start`, `before_agent_start`, `input`, `turn_start`, `tool_call`, `message_end`, `agent_end`, `session_shutdown` |
| **Commands** | `/subagents` (list view), `/subagent-kill` |

## Logging

- **No dedicated logging module** — Console used for diagnostics; session files serve as audit trail
- **Session files** — JSONL session entries written per child for traceability
- **Launch trace** — `src/launch/trace.ts` provides launch tracing utility
- **Stderr capture** — Background children capture stdout/stderr (up to 4KB) for diagnostics

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Subagent Widget** | `src/runtime/widget.ts` — Live TUI widget (SubagentWidgetManager): running children with spinner, elapsed time, activity description, context usage |
| **Overlay components** | `src/tools/overlay/` — Subagent list view with detail panel, keyboard-navigable |
| **Message renderers** | Custom tool call/result renderers in `src/tools/message-renderers.ts` |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Two modes:
  - **Interactive** — Spawns in visible terminal pane (cmux/tmux/zellij/WezTerm) via `interactive.ts`
  - **Background** — Detached headless process via `background.ts` with `child.unref()`
- **No in-process execution** — All children are separate Pi processes
- **Terminal multiplexer** — Auto-detected from environment; controllable via `PI_SUBAGENT_MUX` env var

### Communication
- **Interactive mode** — Waits for shell readiness (poll screen output), sends `pi` command with env vars, polls for done-sentinel file written by EXIT trap
- **Background mode** — Spawns with `--mode json -p`, polls process exit + reads session file
- **Session files** — JSONL session files written by child; parent reads final assistant message on completion
- **Env vars** — `PI_SUBAGENT_*` vars passed to children (surface type, session file path, etc.)

### Lifecycle
- `prep.ts:prepareSubagentLaunch()` — Central prep: loads agent definition, resolves model/tools/skills/extensions/cwd, builds env vars
- `interactive.ts` / `background.ts` — Build pi command, write task artifact, seed child session, spawn
- `background-watch.ts` / `interactive-watch.ts` — Poll for completion (sentinel file or process exit)
- `running-registry.ts` — `wireSubagentSteerBack` delivers result as steer message with `triggerTurn: true`
- `batch-classifier.ts` — Mixed-batch detection: when a single tool batch has mixed sync+async, all become blocking
- `shutdown.ts` — Parent-exit logic (terminate vs continue children)
- `resume-service.ts` — Resume existing session from `.jsonl` file

### Artifacts
- **Session files** — JSONL files at configurable path, seeded with fork/lineage metadata
- **Task artifacts** — `@path` task file written before child spawn
- **Launch metadata** — Written to session file entry before spawn
- **Done sentinel** — Temp file written by EXIT trap for interactive mode completion detection
- **Exit sidecar** — Cleaned up by `exit-sidecar.ts`

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Agent definitions | `.pi/agents/*.md`, `~/.pi/agent/agents/*.md` | YAML frontmatter: name, mode (interactive/background), auto-exit, tools, session-mode, spawning, model, thinking |
| Env vars | `PI_ORCHESTRATOR_MODE`, `PI_SUBAGENT_MUX` | Orchestrator mode and terminal multiplexer selection |
| CLI flags | Passed via child command construction | Model, tools, skills, extensions, cwd |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Agent definitions | `.md` files | ✅ Yes |
| Session files | JSONL session files | ✅ Yes |
| Launch metadata | In session file entries | ✅ Yes |
| Running subagents | In-memory `runningSubagents` map | ❌ No |
| Widget state | In-memory `widgetManager` | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Shell not ready | Interactive mode polls with timeout |
| Multiplexer missing | Falls back to background mode |
| Batch barrier | Mixed sync/async auto-detected; all become blocking to prevent races |
| Session file corruption | Runtime version checking on read |
| Child crash | Non-zero exit detected, stderr captured for diagnostics |
| Stale sentinel | Timeout-based fallback in watch modules |