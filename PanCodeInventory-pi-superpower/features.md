# Features: PanCodeInventory pi-superpower

## Core Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | 8 specialized super_* tools |
| Parallel spawn | ✅ | `super_parallel` fan-out, max 12 tasks, 6 concurrent |
| Background spawn | ✅ | Fire-and-forget |
| Foreground spawn | ✅ | Blocking synchronous execution |

## Specialized Tools (8 total)

| Tool | Purpose | Model Tier |
|------|---------|------------|
| `super_scout` | Codebase structure exploration | fast (deepseek-v4-flash) |
| `super_librarian` | External docs/research | fast |
| `super_think` | Brainstorming, architecture tradeoffs | capable (claude-opus-4-6) |
| `super_plan` | Step-by-step implementation plans | mid (zai/glm-5.1) |
| `super_implement` | Code writing with self-review | mid |
| `super_review` | Code quality + security analysis | mid (gpt-5.5) |
| `super_debug` | Systematic bug fixing | mid (deepseek-v4-pro) |
| `super_parallel` | Multi-agent fan-out dispatch | multiplexer |

## Enforcement System

| Feature | Status | Details |
|---------|--------|---------|
| `/super` toggle | ✅ | Activates/deactivates all super tools and enforcement |
| Workflow decision matrix | ✅ | Forces correct tool selection by task type |
| Methodology enforcement | ✅ | Scout → Think → Plan → Implement → Review → Debug |
| 15 methodology skills | ✅ | Full development lifecycle coverage |

## Agent System

| Feature | Status | Details |
|---------|--------|---------|
| Builtin agents | ✅ | 7 bundled agent definitions |
| Custom agents | ✅ | `~/.pi/agent/agents/` and `.pi/agents/` |
| Agent discovery | ✅ | 3-layer (bundled → user → project) |
| Model per agent | ✅ | Hardcoded in agent frontmatter |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Token/cost display | ✅ | Per-agent usage stats |
| Expanded/collapsed results | ✅ | Summary or full output |
| Tool call rendering | ✅ | Agent activity display |
| Completion notifications | ✅ | Per-agent completion |
| Agent output streaming | ✅ | Real-time JSON stream |

## Skills (15 total)

| Skill | Category |
|-------|----------|
| using-superpowers | Entry/gateway |
| brainstorming, writing-plans, executing-plans | Process |
| test-driven-development, systematic-debugging | Process |
| requesting-code-review, receiving-code-review | Implementation |
| verification-before-completion, finishing-a-development-branch | Implementation |
| subagent-driven-development, dispatching-parallel-agents | Process |
| using-git-worktrees, writing-skills | Meta |

## Unique Differentiators

| Feature | Only in PanCodeInventory? | Why unique |
|---------|--------------------------|-----------|
| **8 specialized agent tools** | Yes | Separate tool per role (scout, librarian, thinker, planner, implementer, reviewer, debugger, parallel) |
| **`/super` toggle** | Yes | Master switch enabling/disabling entire superpowers mode |
| **Workflow decision matrix** | Yes | Forces correct tool selection based on task type |
| **Agent-level model tiering** | Yes | Different LLM models per agent role (fast, mid, capable tiers) |