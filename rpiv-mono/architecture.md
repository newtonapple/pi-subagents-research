# Architecture: rpiv-mono

## Overview

**Package:** `rpiv-mono` | **Author:** juicesharp | **Type:** Monorepo — telemetry, advisor, workflow, voice, web, etc.

A monorepo containing multiple Pi extension packages. The key subagent-relevant packages are:
- **rpiv-telemetry** — Subagent instrumentation and observability (MLflow tracing)
- **rpiv-advisor** — Second-opinion pattern (model asks another model for review, no subagent spawning)

## Architecture Pattern

### Monorepo Structure

```
rpiv-mono/
├── packages/
│   ├── rpiv-telemetry/         # Subagent observability via MLflow
│   ├── rpiv-advisor/           # Second-opinion review pattern
│   ├── rpiv-core/              # Shared utilities
│   ├── rpiv-workflow/          # Workflow skills
│   ├── rpiv-voice/             # Voice interface
│   ├── rpiv-web/               # Web tools
│   └── ...
```

### rpiv-telemetry (Subagent Observability)

Instruments the pi-subagents event bus:

- `instrumentation/subagent-handlers.ts` — Handles lifecycle events (created, started, completed, failed, steered, compacted)
- `providers/mlflow/pi-subagents-tool-bridge.ts` — Bridges events to MLflow
- `providers/mlflow/subagent-spans.ts` — Subagent tracing spans
- `types/events.ts` — Subagent event type definitions

This is a **monitoring/observability layer** for subagents, not a subagent runtime itself.

### rpiv-advisor (Second Opinion)

Implements a pattern where one model asks another model for review. Does not implement subagent spawning — it's a pure "second opinion" workflow within the same session.