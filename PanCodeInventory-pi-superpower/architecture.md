# Architecture: PanCodeInventory pi-superpower

## Overview

**Package:** `@harrypan-12138/pi-superpower` v1.0.0 | **Author:** PanChongshi | **Type:** Standalone superpowers workflow with 8 specialized subagent tools

Superpowers workflow extension with 8 specialized subagent tools (super_scout, super_librarian, super_think, super_plan, super_implement, super_review, super_debug, super_parallel), 15 methodology skills, and a `/super` toggle that activates the entire enforcement system.

## Architecture Pattern

### 6-Step Supervised Multi-Agent Workflow

```
Scout → Think → Plan → Implement → Review → Debug
(super_scout) (super_think) (super_plan) (super_implement) (super_review) (super_debug)

Plus:
super_librarian  - External research (parallel with scout)
super_parallel   - Fan-out for independent tasks
```

### Key Architectural Traits

**Toggle-based Activation (`/super`):**
- When ON: 8 super tools added, enforcement prompt injected, 14 super-only skills made available
- When OFF: super tools removed, enforcement stripped, skills hidden
- `before_agent_start` hook handles toggle on every agent start

**Subprocess-based Runner (`runner.ts`):**
- Each tool spawns fresh `pi --mode json -p --no-session`
- Agent system prompt written to temp file
- Streams JSON events from child process
- Accumulates messages, usage stats, model info
- Parallel pool with configurable concurrency (default 4)

**Agent Discovery (3-layer):**
Bundled → User (`~/.pi/agent/agents/`) → Project (`.pi/agents/`)

### 8 Specialized Agents (with models)

| Tool | Agent | Model | Purpose |
|------|-------|-------|---------|
| super_scout | scout | deepseek-v4-flash | Fast codebase recon |
| super_librarian | librarian | deepseek-v4-flash | External research |
| super_think | thinker | claude-opus-4-6 | Brainstorming, tradeoffs |
| super_plan | planner | zai/glm-5.1 | Step-by-step plans |
| super_implement | worker | zai/glm-5.1 | Code implementation |
| super_review | reviewer | gpt-5.5 | Code quality + security |
| super_debug | debugger | deepseek-v4-pro | Systematic debugging |
| super_parallel | multiplexer | — | Fan-out dispatch |