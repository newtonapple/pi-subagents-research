# Features: coctostan-pi-superpowers-plus

## Core Features

| Feature | Status | Details |
|---------|--------|---------|
| Subagent dispatch | ✅ | Single, parallel (max 8), chain modes |
| Workflow enforcement | ✅ | TDD, debug, verification monitors |
| Plan tracker TUI | ✅ | Task list with progress widget |
| Skills (12) | ✅ | Full Superpowers workflow methodology |

## Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent | ✅ | `subagent({ agent, task })` |
| Parallel spawn | ✅ | `subagent({ tasks: [...] })` with semaphore (default 6) |
| Chain spawn | ✅ | Sequential with `{previous}` template |
| Agent discovery | ✅ | Bundled → user → project |
| Agent scope modes | ✅ | "user", "project", "both" |
| Custom agents | ✅ | `.pi/agents/*.md` YAML frontmatter |
| Inactivity timeout | ✅ | 120s default |
| Absolute timeout | ✅ | 10min default, configurable |
| Process lifecycle | ✅ | `ProcessTracker` kills on parent exit |
| Env filtering | ✅ | Whitelist-based env passthrough |
| Structured output | ✅ | Files changed, tests ran, TDD violations |

## Workflow Monitor Features

| Feature | Status | Details |
|---------|--------|---------|
| TDD enforcement | ✅ | State machine: idle → red → green → refactor |
| Debug discipline | ✅ | Root cause before fix enforcement |
| Verification gate | ✅ | Blocks commit/push/PR without verification |
| Workflow phases | ✅ | 6 phases with boundary prompts |
| Branch safety | ✅ | First-write branch notice |
| Warning escalation | ✅ | Dialog after ≥2 violations |
| Skip-confirmation | ✅ | Interactive gate for phase skipping |
| Reference tool | ✅ | On-demand TDD/debug reference content |

## Bundled Agents

| Agent | Tools | Purpose |
|-------|-------|---------|
| implementer | read, write, edit, bash, lsp | TDD implementation |
| worker | read, write, edit, bash, lsp | General-purpose |
| code-reviewer | read, bash (read-only) | Production readiness |
| spec-reviewer | read, bash (read-only) | Plan compliance |

## Skills (12 bundled)

| Skill | Role |
|-------|------|
| brainstorming | Phase 1 |
| writing-plans | Phase 2 |
| executing-plans | Phase 3 |
| verification-before-completion | Phase 4 |
| requesting-code-review | Phase 5 |
| finishing-a-development-branch | Phase 6 |
| test-driven-development | Cross-cutting |
| systematic-debugging | Cross-cutting |
| using-git-worktrees | Supporting |
| dispatching-parallel-agents | Supporting |
| subagent-driven-development | Supporting |
| receiving-code-review | Supporting |

## Unique Differentiators

| Feature | Only in coctostan-plus? | Why unique |
|---------|------------------------|-----------|
| **All-in-one: enforcement + subagent + plan tracker** | Yes | Single install provides workflow methodology, subagent dispatch, and TUI plan tracking |
| **TDD state machine** | Yes | Full idle→red→green→refactor cycle with test-before-code enforcement |
| **Debug discipline monitor** | Yes | Detects fix-without-investigation violations |
| **Verification gate on git operations** | Yes | Blocks commit/push/PR without passing verification |
| **6-phase workflow tracking** | Yes | Brainstorm → plan → execute → verify → review → finish with boundary prompts |
| **Warning escalation dialog** | Yes | Interactive dialog after repeated violations |