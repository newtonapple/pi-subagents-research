# Architecture: pi-agent-flow

## Overview

**Package:** `pi-agent-flow` v2.2.27 | **Author:** tuanhung303 | **Type:** Standalone flow-based multi-agent dispatcher

A flow-state transition system for Pi that forks tasks into isolated child processes. Each child is a fully independent Pi agent with a forked session snapshot, scoped system prompt, specific mission, limited tools, and hard timeout. Supports parallel execution, audit loops, and structured result output.

## Architecture Pattern

### Fork-Based Multi-Agent System

```
Parent Pi Session
  │
  ├── flow({ flow: [{ type: "scout", ... }, { type: "build", ... }] })
  │     │
  │     ├── buildSnapshotWithCompression() — 6-stage sanitization
  │     ├── resolveFlowModelCandidates() — primary + fallback
  │     │
  │     ├── executeFlows()
  │     │     ├── Detect cycle violations
  │     │     ├── Group build+audit into ping-pong groups
  │     │     ├── Run regular flows in parallel
  │     │     └── Run ping-pong groups sequentially
  │     │
  │     └── executeSingleFlow()
  │           ├── resolve complexity → timeout
  │           ├── attempt model candidates (failover)
  │           └── runFlow() → spawn isolated Pi child
  │
  └── Structured output extraction → render results
```

### Ping-Pong Audit Loop

After each parallel build batch, an audit flow runs against all outputs. If anything needs rework, feedback is consolidated and the build runs again. Max cycles = `auditLoop + 1`.

### 7 Builtin Flow Agents

| Agent | Tier | Max Depth | Purpose |
|-------|------|-----------|---------|
| scout | lite | 3 | Map codebases |
| debug | lite | 0 | Root cause analysis |
| trace | lite | auto | Quick reads |
| build | flash | 0 | Implement code |
| audit | flash | 0 | Review correctness |
| ideas | full | auto | Brainstorming |
| craft | full | 0 | Complex refactors |

### Complexity → Timeout Mapping

| Complexity | Timeout | Audit Loops |
|------------|---------|-------------|
| snap | 120s | 0 |
| simple | 300s | 0 |
| moderate | 600s | 1 |
| complex | 900s | 2 |
| intricate | 1200s | 3 |