# Architecture: pi-interactive-shell

**Package:** `pi-interactive-shell` v0.13.0 | **Author:** Nico Bailon

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool** | `interactive_shell` — sole agent-facing tool with 4 modes: interactive, hands-free, dispatch, monitor |
| **Commands** | `/spawn`, `/attach`, `/dismiss` |
| **Shortcut** | `Alt+Shift+F` — focus/unfocus overlay |
| **Lifecycle hooks** | `session_start` (background widget, terminal input intercept), `session_shutdown` (cleanup) |
| **Result delivery** | `pi.sendMessage()` with `triggerTurn: true` for dispatch/monitor completion |
| **Skill** | `skills/pi-interactive-shell/SKILL.md` teaches agent how to use the tool |
| **Config** | `~/.pi/agent/interactive-shell.json` (global) + `.pi/interactive-shell.json` (project) |

## Logging

- **No dedicated logging module** — No file-based logger
- **PTY output buffer** — 1MB raw output buffer (trimmed to 500KB when exceeded) via `pty-log.ts`
- **Event history** — Ring buffer of 200 events per session in `InteractiveShellCoordinator`
- **Rate limiting** — 60s minimum interval between status queries

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Overlay Component** | `overlay-component.ts` — Full terminal viewport rendered in Pi TUI; handles keyboard input, state machine (running→exited→dialog→hands-free), timeout countdown |
| **Reattach Overlay** | `reattach-overlay.ts` — Lighter overlay for reattaching to existing background sessions |
| **Background Widget** | `background-widget.ts` — Live widget showing background sessions in Pi TUI |
| **PTY→Terminal pipeline** | `pty-session.ts` → xterm-headless → WriteQueue → getViewportLines → cell-to-SGR renderer → overlay renders to TUI |
| **Notification utils** | `notification-utils.ts` — Builds notification strings for dispatch completions, monitor events |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()` via zigpty** — PTY-based subprocess control; zigpty provides cross-platform PTY (prebuilt binaries, no node-gyp)
- **No `child_process.fork()`** — No IPC channel
- **No in-process execution**

### Communication
- **PTY data events** — `PtyTerminalSession` emits `onData` events from zigpty
- **xterm-headless** — Full terminal emulation in-process; cell-to-SGR converter for ANSI re-emission
- **WriteQueue** — Guarantees ordered PTY→xterm writes even when DSR responses interleave
- **Dispatch mode** — Returns immediately, agent gets `triggerTurn` on completion
- **Hands-free mode** — Agent polls periodically for output
- **Monitor mode** — Stream matching, poll-diff, file-watch strategies with trigger callbacks

### Lifecycle
- `index.ts` (1902 LOC) — Tool registration, 4 execution branches, monitor compilation, config loading
- `runtime-coordinator.ts` — Singleton: overlay state, monitor instances, widget lifecycle, completion suppression
- `session-manager.ts` — Background + active session registries, auto-cleanup watchers (30s), human-readable session slugs
- `headless-monitor.ts` — Stream matching, poll-diff ticking, file-watch support, quiet timer, timeout, dedup, cooldowns
- `spawn.ts` — Spawn argument parser, worktree creation, git operations, command building
- `session-query.ts` — Output query with rate limiting, pagination, drain mode

### Artifacts
- **No persistent files** — No temp files, no session files, no logs produced
- **In-memory output buffer** — 1MB cap, trimmed to 500KB

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Global config | `~/.pi/agent/interactive-shell.json` | 30+ settings: spawn, monitor, PTY, overlay, timeout |
| Project config | `.pi/interactive-shell.json` | Same schema, project overrides global |
| CLI flags | Via tool parameters | Spawn agent, mode, worktree, command |
| Monitor config | Inline in tool call | Strategy, triggers, fileWatch, poll, throttle, detector, persistence |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Config | JSON files | ✅ Yes |
| Background sessions | In-memory registry | ❌ No (exit on parent shutdown) |
| Monitor event history | In-memory ring buffer (200 max) | ❌ No |
| PTY output buffer | In-memory (1MB cap) | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Shell process crash | Detected via exit code, notification sent |
| Timeout | Configurable timeout, countdown in overlay |
| Quiet threshold | Auto-completion after configurable idle period |
| PTY spawn failure | zigpty not available → error returned |
| Multiplexer missing | Falls back gracefully |
| Rate limit exceeded | 60s minimum interval enforced |
| Dedup | Exact-line + per-trigger cooldown windows |