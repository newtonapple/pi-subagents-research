# Architecture: coctostan-pi-superpowers-plus

## Overview

**Package:** `pi-superpowers-plus` v0.4.1 | **Author:** coctostan | **Type:** Workflow enforcement + subagent + plan tracker (all-in-one)

An all-in-one extension package providing structured workflow skills, active workflow enforcement monitors (TDD, debug, verification), a subagent dispatch extension, and a plan tracker TUI widget. Built on the Superpowers workflow model.

## Architecture Pattern

### Three-Extension Bundle

```
Package: pi-superpowers-plus (3 extensions registered)
├── extensions/subagent/index.ts      # Subagent dispatch tool
├── extensions/workflow-monitor.ts    # TDD, debug, verification enforcement
└── extensions/plan-tracker.ts        # Task progress TUI widget

Plus: 12 skills in skills/ directory
```

### Event-Driven Enforcement

The workflow monitor hooks into Pi's lifecycle events:

| Event | Handler |
|-------|---------|
| `input` | Skill detection, skip-confirmation gate |
| `tool_call` | TDD violation detection, verification gate, branch safety |
| `tool_result` | Violation injection, test result parsing |
| `agent_end` | Boundary prompt user dialog |

### Subagent Extension

```
subagent({ agent, task })  → spawn pi --mode json -p --no-session
subagent({ tasks: [...] }) → parallel (max 8, concurrency limit)
subagent({ chain: [...] }) → sequential with {previous} template
```

- Inactivity timeout (120s) + absolute timeout (10min configurable)
- Agent discovery from bundled → user → project
- Semaphore-based concurrency (default 6)

### Workflow Monitors (4 subsystems)

| Monitor | State Machine | Purpose |
|---------|--------------|---------|
| TDD | idle → red-pending → red → green → refactor | Enforce test-before-code |
| Debug | inactive → active → fix attempts → pass | Detect root-cause-before-fix |
| Verification | verified/unverified | Gate commit/push/PR |
| Workflow Tracker | 6 phases (brainstorm→plan→execute→verify→review→finish) | Phase boundary prompts |