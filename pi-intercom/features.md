# Features: pi-intercom

## Core Features

| Feature | Status | Details |
|---------|--------|---------|
| Session list | ✅ | Discover connected Pi sessions |
| Send message | ✅ | Fire-and-forget |
| Ask (blocking) | ✅ | Send + wait for reply (10min timeout) |
| Reply | ✅ | Reply to pending inbound ask |
| Pending list | ✅ | Unresolved inbound asks |
| Connection status | ✅ | Show broker state |

## Subagent Bridge Features

| Feature | Status | Details |
|---------|--------|---------|
| `contact_supervisor` tool | ✅ | Conditional tool in child sessions |
| `need_decision` | ✅ | Blocking ask to supervisor |
| `interview_request` | ✅ | Structured multi-question format |
| `progress_update` | ✅ | Fire-and-forget progress |
| Subagent event routing | ✅ | Control/result events via intercom |

## Protocol & Broker

| Feature | Status | Details |
|---------|--------|---------|
| Auto-spawned broker | ✅ | No manual daemon management |
| Unix socket or named pipe | ✅ | Cross-platform |
| Length-prefixed JSON | ✅ | 4-byte BE length prefix |
| Presence broadcast | ✅ | Lifecycle-driven status updates |
| Auto-shutdown | ✅ | 5s idle timeout |
| Exponential backoff reconnect | ✅ | 1s→2s→5s→10s→30s |
| PID-locked spawn | ✅ | Duplicate broker prevention |

## UI Features

| Feature | Status | Details |
|---------|--------|---------|
| Session list overlay | ✅ | Keyboard navigable session picker |
| Message compose overlay | ✅ | Single-line input with target info |
| Inline message rendering | ✅ | Boxed card with sender, reply hint |
| Session status | ✅ | Presence with cwd, model, tool name |

## Unique Differentiators

| Feature | Only in pi-intercom? | Why unique |
|---------|---------------------|-----------|
| **1:1 inter-session messaging** | Yes | Direct Pi-to-Pi session communication |
| **Auto-spawned broker** | Yes | No daemon to manage; file lock prevents duplicates |
| **Subagent contact_supervisor bridge** | Yes | Child agents can ask supervisor for decisions |
| **Idle-gated delivery** | Yes | Messages queued when busy, auto-reply when non-interactive |
| **Lifecycle-driven presence** | Yes | Tool name, thinking level, agent state broadcast via hooks |