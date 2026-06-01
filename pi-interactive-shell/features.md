# Features: pi-interactive-shell

## Core Features

| Feature | Status | Details |
|---------|--------|---------|
| Interactive overlay | ✅ | User watches/takes over CLI subprocess |
| Hands-free mode | ✅ | Agent polls output periodically |
| Dispatch mode | ✅ | Fire-and-forget with completion notification |
| Monitor mode | ✅ | Stream/poll-diff/file-watch triggers |
| PTY via zigpty | ✅ | Cross-platform, no node-gyp |
| xterm-headless rendering | ✅ | Full terminal emulation in-process |

## Dispatch/Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Task delegation | ✅ | Spawn subagent in dispatch mode |
| Completion notification | ✅ | `triggerTurn` on completion |
| Background sessions | ✅ | Persisted across mode switches |
| Session reattach | ✅ | Re-open overlay for background session |
| Session list/dismiss | ✅ | `listBackground`, `dismissBackground` |
| Spawn with worktree | ✅ | Git worktree isolation for agents |
| Spawn fork mode | ✅ | Forked Pi session for agent |

## Monitor Features

| Feature | Status | Details |
|---------|--------|---------|
| Stream matching | ✅ | Line-by-line trigger detection |
| Poll-diff detection | ✅ | Periodic snapshot comparison |
| File-watch triggers | ✅ | Node.js fs.watch integration |
| Detector commands | ✅ | External filter/promote/transform |
| Trigger deduplication | ✅ | Exact-line + per-trigger cooldown |
| Event throttling | ✅ | Rate-limited event delivery |

## UI & Interaction

| Feature | Status | Details |
|---------|--------|---------|
| TUI overlay | ✅ | Render terminal viewport in Pi |
| Keyboard shortcuts | ✅ | `Alt+Shift+F` focus/unfocus |
| Background widget | ✅ | Live background session display |
| Session pagination | ✅ | Offset-based output queries |
| Completion/transfer output | ✅ | Handoff preview/snapshot |
| Notification utilities | ✅ | Completion, monitor events |

## Unique Differentiators

| Feature | Only in pi-interactive-shell? | Why unique |
|---------|------------------------------|-----------|
| **PTY-based subagent control** | Yes | Full terminal emulation with zigpty |
| **Monitor mode with triggers** | Yes | Stream match, poll-diff, file-watch for event-driven wakeup |
| **Interactive/hands-free/dispatch/ monitor modes** | Yes | Complete spectrum of agent supervision modes |
| **Spawn with worktree** | Yes | Git worktree isolation on spawn |
| **Detector commands** | Yes | External filter scripts for monitor events |
| **Single PTY + xterm rendering** | Yes | Full in-process terminal emulation |