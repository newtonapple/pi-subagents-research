# Architecture: pi-superagents

## Overview

**Package:** `@teelicht/pi-superagents` v0.9.1 | **Author:** Thomas Lichtenecker | **Type:** Standalone superpowers workflow with subagent runtime

A Superpowers workflow implementation using subagents. Originated as a fork of nicobailon-pi-subagents, now heavily customized. Features a full subagent executor, model tiers, Plannotator integration, run history, and rich TUI overlays. Bundles 9 agents across the Superpowers workflow (brainstorm → plan → implement → review → debug).

## Architecture Pattern

### Layered Design

```
┌──────────────────────────────────────────────┐
│              Pi Extension API                 │
│  registerTool, registerCommand, on("input")  │
├──────────────────────────────────────────────┤
│           Extension Entry (index.ts)          │
│  ┌─────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ Tools   │ │Commands  │ │Input Intercept│   │
│  │subagent │ │/sp-*     │ │/skill:* → SP  │   │
│  │done/ping│ │/sp-set-  │ │               │   │
│  │plan/spec│ │tings     │ │               │   │
│  │ review  │ │/subagents│ │               │   │
│  │         │ │-status   │ │               │   │
│  └────┬────┘ └────┬─────┘ └──────┬────────┘   │
├───────┴───────────┴──────────────┴───────────┤
│           Execution Orchestration              │
│  subagent-executor.ts (route + dispatch)       │
│  execution-planner.ts (plan child runs)        │
│  child-runner.ts (spawn Pi subprocess)         │
│  result-delivery.ts (join + envelope)          │
├───────────────────────────────────────────────┤
│         Configuration & Policy                 │
│  config-store.ts + superpowers-policy.ts       │
│  superpowers-config.ts + workflow-profile.ts   │
├───────────────────────────────────────────────┤
│         Prompt Construction (Superpowers)      │
│  root-prompt.ts + prompt-dispatch.ts           │
│  skill-entry.ts + workflow-profile.ts          │
├───────────────────────────────────────────────┤
│              Agent Definitions (9 bundled)      │
│  agents/agents.ts → .md discovery              │
└───────────────────────────────────────────────┘
```

### Agent Roles (9 bundled)

| Agent | Tier | Mode | Tools | Max Depth |
|-------|------|------|-------|-----------|
| **sp-brainstorm** | — | entrypoint/interactive | — | — |
| **sp-plan** | — | entrypoint/interactive | — | — |
| **sp-implement** | — | entrypoint/interactive | — | — |
| **sp-recon** | cheap | role/headless | — | 0 |
| **sp-research** | cheap | role/headless | — | 0 |
| **sp-implementer** | cheap | role/headless | bash, write | 0 |
| **sp-spec-review** | balanced | role/headless | — | 0 |
| **sp-code-review** | balanced | role/headless | — | 0 |
| **sp-debug** | max | role/headless | bash | 0 |

Entrypoint agents are interactive (user-facing slash commands). Role agents are headless (called by `subagent` tool) and have `maxSubagentDepth: 0`.

### Key Design Decisions

1. **Bounded roles** — Role agents cannot delegate further (`maxSubagentDepth: 0`)
2. **Tool policy by role** — Delegation tools stripped from bounded roles; read-only baseline
3. **Hidden contract pattern** — Full root-session contract delivered as hidden custom message
4. **Model tiers** — `cheap`, `balanced`, `max` resolve via config to concrete models
5. **Lifecycle sidecars** — Atomic `.exit` files for child→parent signals (done/ping)
6. **Conservative synchronous** — No async/blocking user-facing switches