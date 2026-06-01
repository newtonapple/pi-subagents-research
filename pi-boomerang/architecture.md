# Architecture: pi-boomerang

## Overview

**Package:** `pi-boomerang` v0.6.6 | **Author:** Nico Bailon | **Type:** Autonomous task execution with context summarization

Token-efficient autonomous task execution with context collapse. Executes a task autonomously, captures the interaction history, summarizes it via the `/tree` navigation system, and replaces the raw turn history with a compact handoff. Supports chains, rethrow loops, anchor mode, and auto mode.

## Architecture Pattern

### Single-File Event-Driven Middleware

A single `index.ts` (~2400 lines) intercepts agent lifecycle events:

| Hook | Purpose |
|------|---------|
| `input` | Captures user text for auto-boomerang wrap |
| `before_agent_start` | Injects BOOMERANG_MODE_ACTIVE system prompt |
| `agent_end` | Triggers context summarization |
| `session_before_tree` | Generates summary from session entries |
| `session_before_compact` | Cancels double-summarization race |
| `session_start` | Resets state, restores model/thinking |
| `session_shutdown` | Resets state |

### Data Flow

```
/boomerang "fix auth"
  → startTask() → pi.sendUserMessage() → boomerangActive = true
  → before_agent_start: inject BOOMERANG_INSTRUCTIONS
  → [Agent executes task]
  → agent_end: navigateTree() → session_before_tree: generate summary
  → triggerHiddenOrchestratorHandoff() → hidden boomerang-handoff message
```

### Key Features

- **Prompt Templates:** `/boomerang /commit "msg"` references `.pi/prompts/commit.md`
- **Chains:** `/boomerang /scout "X" -> /planner "Y" -> /impl "Z"` with sequential execution
- **Rethrow:** `--rethrow N` runs task N times with summaries between passes
- **Anchor:** `/boomerang anchor` sets a point where accumulated summaries live
- **Auto:** `/boomerang auto on` / `Ctrl+Alt+B` — wraps next normal prompt
- **Agent tool:** `boomerang({ task })` callable by LLM