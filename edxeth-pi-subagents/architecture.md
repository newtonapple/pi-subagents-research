# Architecture: edxeth-pi-subagents

## Overview

**Package:** `pi-subagents` v2.1.1 | **Author:** edxeth | **Type:** Standalone event-driven subagent runtime

A highly curated multi-agent framework for Pi. Began as a fork of `HazAT/pi-interactive-subagents`, then grew into a major refactor. Features orchestrator mode, interactive terminal panes (cmux/tmux/zellij/WezTerm), background workers, async parallelism, forked context, and a live TUI widget.

## Architecture Pattern

### Event-Driven Extension Architecture

```
┌──────────────────────────────────────────────┐
│         Pi Session Lifecycle Events          │
│  session_start, before_agent_start, input,   │
│  turn_start, tool_call, message_end,         │
│  agent_end, session_shutdown                 │
├──────────────────────────────────────────────┤
│           Extension Wiring (subagents.ts)     │
│  ┌──────────────────┐  ┌──────────────────┐   │
│  │   Tool System    │  │  Launch System   │   │
│  │ subagent tool    │  │ interactive.ts   │   │
│  │ subagent_resume  │  │ background.ts    │   │
│  │ subagent_kill    │  │ child-command.ts │   │
│  │ set_tab_title    │  │ prep.ts          │   │
│  └──────────────────┘  └──────────────────┘   │
│  ┌──────────────────┐  ┌──────────────────┐   │
│  │  Runtime System  │  │  Session System  │   │
│  │ state.ts         │  │ session.ts       │   │
│  │ running-registry │  │ session-files.ts │   │
│  │ wait.ts          │  │ exit-sidecar.ts  │   │
│  │ widget.ts        │  │ fork-session-mgr │   │
│  │ resume-service   │  │                  │   │
│  │ shutdown.ts      │  │                  │   │
│  └──────────────────┘  └──────────────────┘   │
└──────────────────────────────────────────────┘
```

### Event Hooks (in lifecycle order)

| Hook | Purpose |
|------|---------|
| `session_start` | Initialize state, apply lineage, restrict tools in orchestrator mode |
| `before_agent_start` | Inject orchestrator system prompt, ambient awareness roster |
| `input` | Reset batch-stop request |
| `turn_start` | Reset batch-stop request |
| `tool_call` | Detect blocking vs async launches, classify batch |
| `message_end` | Mixed-batch classifier |
| `agent_end` | Mark initial-prompt launch complete |
| `session_shutdown` | Cleanup: abort controllers, shutdown children |

### Tools Registered

| Tool | Description |
|------|-------------|
| `subagent` | Launch one or more helpers; supports `children[]` for parallel |
| `subagent_resume` | Resume previous session from .jsonl |
| `subagent_kill` | Stop running subagent by ID or name |
| `set_tab_title` | Update terminal tab title (optional) |

### Child-Protocol Tools

| Tool | Purpose |
|------|---------|
| `subagent_done` | Child signals completion (non-auto-exit agents) |
| `caller_ping` | Child sends message to parent and exits |

### Two Launch Modes

**Interactive:** Create terminal pane (cmux/tmux/zellij/WezTerm) → wait for shell → send pi command → watch for done sentinel → read session file.

**Background:** Build pi command args → spawn detached child → watch for exit → read session file.

### Orchestrator Mode

`PI_ORCHESTRATOR_MODE=1`: Only subagent/subagent_resume/subagent_kill/set_tab_title remain. Full orchestrator system prompt replaces Pi's default. Children don't inherit orchestrator mode.

### Session Modes

| Mode | Session Tree | Model Context |
|------|-------------|---------------|
| `standalone` | Not attached | Fresh |
| `lineage-only` | Attached as child | Fresh (has parentSession header) |
| `fork` | Attached as child | Copies parent transcript + boundary marker |