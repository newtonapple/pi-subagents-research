# Architecture: tintinweb-pi-subagents

## Overview

**Package:** `@tintinweb/pi-subagents` v0.8.0 | **Author:** tintinweb | **Type:** Standalone subagent runtime

A production-quality, Claude Code-style multi-agent orchestration layer for the Pi coding agent. Wraps Pi's session creation API in a sophisticated lifecycle manager with concurrency control, batched notifications, mid-run intervention, session continuity, resource isolation, persistent memory, scheduling, and cross-extension integration.

## Architecture Pattern

### Layered Event-Driven Architecture

```
┌──────────────────────────────────────────────┐
│              Pi Extension API                 │
│  registerTool() | registerCommand() | on()   │
├──────────────────────────────────────────────┤
│            Extension Entry (index.ts)         │
│  ┌─────────┐ ┌─────────┐ ┌───────────────┐   │
│  │ Tools   │ │/agents  │ │MessageRenderer │   │
│  │ Agent   │ │ command │ │subagent-not-   │   │
│  │get_sub- │ │         │ │ification       │   │
│  │agent_res│ │         │ └───────────────┘   │
│  │steer_sub│ │         │                     │
│  │_agent   │ └─────────┘                     │
│  └────┬────┘                                 │
│       │                                       │
├───────┴──────────────────────────────────────┤
│         Agent Lifecycle & Manager            │
│  ┌──────────┐ ┌─────────┐ ┌──────────────┐  │
│  │AgentMgr  │ │AgentRun │ │ AgentTypes    │  │
│  │concurrency│ │ spawn   │ │registry+     │  │
│  │ queue     │ │ resume  │ │custom agents │  │
│  └──────────┘ └─────────┘ └──────────────┘  │
├──────────────────────────────────────────────┤
│       Cross-Cutting Subsystems               │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────────┐│
│  │Sched │ │Memory│ │Skill │ │Worktree      ││
│  │uler  │ │      │ │Loader│ │Isolation     ││
│  └──────┘ └──────┘ └──────┘ └──────────────┘│
│  ┌──────┐ ┌──────────┐ ┌──────────────────┐  │
│  │Set-  │ │Cross-ext │ │UI: Widget +      │  │
│  │tings │ │RPC/Events│ │Conv Viewer       │  │
│  └──────┘ └──────────┘ └──────────────────┘  │
└──────────────────────────────────────────────┘
```

### Key Integration Points with Pi

| Surface | Details |
|---------|---------|
| **Tools** | `Agent` (spawn), `get_subagent_result` (poll), `steer_subagent` (mid-run) |
| **Commands** | `/agents` — running agents, types, scheduled jobs, settings |
| **Lifecycle hooks** | `session_start`, `session_before_switch`, `session_shutdown`, `tool_execution_start` |
| **Message renderer** | `subagent-notification` — themed background-completion notifications |
| **Event bus** | 10+ lifecycle events (`subagents:created`, `subagents:completed`, etc.) |
| **Cross-extension RPC** | `subagents:rpc:{ping,spawn,stop}` with requestId-scoped reply channels |
| **Global registry** | `Symbol.for("pi-subagents:manager")` singleton for cross-package consumers |

## Core Subsystem Architecture

### 1. Agent Runner (`src/agent-runner.ts`)

The core execution engine. Flow for a single subagent spawn:

```
Agent() tool call
  ↓
detectEnv (git, platform)
  ↓
resolveModel (exact → fuzzy match)
  ↓
buildAgentPrompt (prompt_mode: replace | append)
  ↓
DefaultResourceLoader (fresh context)
  ↓
createAgentSession (Pi SDK)
  ↓
bindExtensions, subscribe to lifecycle events
  ↓
session.prompt(...) → streams output
  ↓
Return: { responseText, session, aborted, steered }
```

### 2. Agent Manager (`src/agent-manager.ts`)

Concurrency model:
- **Foreground agents** bypass queue (block parent)
- **Background agents** queued if `runningBackground >= maxConcurrent` (default 4)
- **Scheduled fires** always use `bypassQueue: true`
- Queue drains as agents complete

### 3. Group Join System (`src/group-join.ts`)

Background notification strategies:
- `async` — each agent notifies individually
- `group` — force group all in batch
- `smart` (default) — auto-group 2+ agents in same turn via debounce

Group timeout: 30s first batch, 15s straggler re-batch.

### 4. Scheduling (`src/schedule.ts` + `schedule-store.ts`)

Three formats: cron (6-field), interval (`5m`, `1h`), one-shot (`+10m` or ISO). PID-locked persistence at `<cwd>/.pi/subagent-schedules/<sessionId>.json`.

### 5. Memory System (`src/memory.ts`)

Three scopes: `user` (`~/.pi/agent-memory/`), `project` (`<cwd>/.pi/agent-memory/`), `local` (`<cwd>/.pi/agent-memory-local/`). MEMORY.md index (max 200 lines) + separate files with frontmatter. Symlink attack protection.

### 6. Settings (`src/settings.ts`)

Project (`<cwd>/.pi/subagents.json`) overrides global (`~/.pi/agent/subagents.json`). Sanitized ceilings. Emits lifecycle events on mutation.

### 7. UI Layer

- **Widget** (`agent-widget.ts`): Persistent above-editor display with animated spinner, per-agent stats (turns, tokens, context %), activity description, auto-collapse.
- **Conversation viewer** (`conversation-viewer.ts`): Modal overlay with live session message scroll, auto-scroll, pause-on-scroll-up, capped at 70%×90% terminal.
- **Schedule menu** (`schedule-menu.ts`): List + cancel with confirm.

## Data Flow: End-to-End Background Agent

```
User/LLM calls Agent({ task, background: true })
  ↓
runAgent() → creates session, starts execution
  ↓
AgentManager.onComplete() fires on completion
  ↓
GroupJoinManager decides: individual nudge or hold for group
  ↓
sendMessage(triggerTurn: true) delivers result to parent
```

## Key Design Decisions

1. **Claude Code UX fidelity** — Identical tool names, param shapes, themed notifications, output file format
2. **Race-condition-safe** — `resultConsumed` pre-marked before await, explicitly tested
3. **Graceful max_turns** — Soft steer at limit → grace turns → hard abort (status: steered vs completed vs aborted)
4. **Symlink rejection everywhere** — Intentional deviation from Pi which follows symlinks
5. **PID-locked schedule store** — Survives crashes without corruption