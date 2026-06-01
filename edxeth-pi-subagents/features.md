# Features: edxeth-pi-subagents

## Core Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | `subagent({ name, task })` |
| Parallel spawn | ✅ | `children[]` in single tool call |
| Chain spawn | ✅ | Sequential execution |
| Background spawn | ✅ | Detached headless processes |
| Foreground spawn | ✅ | Visible terminal pane, parent blocks |
| Interactive spawn | ✅ | cmux/tmux/zellij/WezTerm panes |
| Orchestrator mode | ✅ | Parent restricted to delegation-only tools |
| Session resume | ✅ | Resume from .jsonl session file |
| Subagent cancellation | ✅ | `subagent_kill` by ID or name |

## Agent Management

| Feature | Status | Details |
|---------|--------|---------|
| Markdown agent files | ✅ | `.pi/agents/*.md` with YAML frontmatter |
| Agent discovery | ✅ | Project + user directories |
| Custom agent types | ✅ | User-defined agents with full frontmatter |
| Model selection per agent | ✅ | Per-agent model override |
| Thinking level per agent | ✅ | Per-agent reasoning level |
| Tool allow/deny per agent | ✅ | Tool allowlists per agent type |
| Ambient awareness | ✅ | Hidden roster showing available agents |
| Auto-exit detection | ✅ | Non-TUI children detected automatically |

## Launch & Runtime

| Feature | Status | Details |
|---------|--------|---------|
| Terminal multiplexer support | ✅ | cmux, tmux, zellij, WezTerm |
| Batch barrier sync | ✅ | Mixed batch classified as blocking |
| Forked context | ✅ | Child inherits parent transcript |
| Lineage-only mode | ✅ | Fresh context, parent link in header |
| Standalone mode | ✅ | Clean context, no parent link |
| Auto-kill on parent exit | ✅ | Children terminate when parent closes |
| Async delivery | ✅ | Background results via steer message |
| Widget system | ✅ | Live refreshing above-editor display |
| Artifact storage | ✅ | Session files and task artifacts persisted |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Live TUI widget | ✅ | Running children, spinner, elapsed time |
| Expanded/collapsed results | ✅ | Toggle between summary and full output |
| Tool call rendering | ✅ | Tool call display in parent |
| Agent output streaming | ✅ | Real-time output streaming |
| Subagent list view | ✅ | `/subagents` overlay with detail |
| Cost tracking | ✅ | Per-agent cost display |

## Unique Differentiators

| Feature | Only in edxeth? | Why unique |
|---------|----------------|-----------|
| **Orchestrator mode** | Yes | Parent restricted to only delegation tools |
| **Terminal multiplexer support** | Yes | cmux/tmux/zellij/WezTerm with auto-detection |
| **Ambient awareness roster** | Yes | Hidden context message listing available agents |
| **Auto-kill on parent exit** | Yes | Children auto-terminate when parent closes |
| **Batch barrier classification** | Yes | Mixed sync/async batch auto-detected |