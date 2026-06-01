# Architecture: pi-interactive-shell

## Overview

**Package:** `pi-interactive-shell` v0.13.0 | **Author:** Nico Bailon | **Type:** Interactive CLI overlay with subagent dispatch

Run AI coding agents in Pi TUI overlays with interactive, hands-free, and dispatch supervision modes. Pi controls the subprocess via a real PTY (zigpty), and the user watches, takes over, or transfers output. Supports dispatch mode for fire-and-forget subagent task delegation.

## Architecture Pattern

### Singleton Coordinator + PTY

```
┌──────────────────────────────────────────────┐
│    InteractiveShellCoordinator (singleton)    │
│  overlay state + monitors + completion        │
│  suppression + background widget              │
├──────────────────────────────────────────────┤
│         ShellSessionManager (singleton)        │
│  background registry + active sessions +      │
│  auto-cleanup watchers                        │
├──────────────────────────────────────────────┤
│  PtyTerminalSession (zigpty)                   │
│  PTY process → WriteQueue → xterm-headless    │
│  → cell-to-SGR renderer → overlay component   │
├──────────────────────────────────────────────┤
│        HeadlessDispatchMonitor                 │
│  Stream matching, poll-diff, file-watch,      │
│  quiet timer, timeout, dedup, cooldowns       │
└──────────────────────────────────────────────┘
```

### Tool: `interactive_shell` (4 branches)

| Mode | Description |
|------|-------------|
| Interactive | Blocks agent, user controls overlay |
| Hands-free | Returns immediately, agent polls periodically |
| Dispatch | Fire-and-forget, notification on completion |
| Monitor | Stream/poll-diff/file-watch triggers |

### Dispatch Mode (Subagent-Adjacent)

When used with `mode: "dispatch"`, this extension delegates tasks to subagents. Pi controls the subprocess while the user watches, and a `triggerTurn` notification fires when the subagent completes.

### Overlay State Machine

```
running ──→ exited ──→ [countdown] ──→ close
  │            │
  │            └──→ detach-dialog ──→ transfer | background | kill | cancel
  └──→ hands-free ──→ exit/transfer/user-takeover
```