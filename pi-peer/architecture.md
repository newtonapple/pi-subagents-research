# Architecture: pi-peer

## Overview

**Package:** `@cryptolibertus/pi-peer` v0.24.0 | **Author:** CryptoLibertus | **Type:** Peer-to-peer subagent + coordination

Local Pi-to-Pi collaboration with peer discovery, task dispatch, goal board, hive/swarm coordination, and subagent spawning. Peers coordinate via Unix socket messaging without a central planner — they self-select work from a flat goal board.

## Architecture Pattern

### Hybrid Event-Driven + Message-Passing

```
┌──────────────────────────────────────────────┐
│         Pi Extension Layer                    │
│  index.ts → slash commands, tools, hooks      │
├──────────────────────────────────────────────┤
│          Runtime Layer (runtime.mjs)          │
│  PeerComms + LocalPeerTransport +             │
│  InboundPromptBridge + control ledger         │
├──────────────────────────────────────────────┤
│          Comms Layer (comms.mjs)              │
│  PeerComms class: send/await/cancel,          │
│  MemoryPeerRegistry, conversation tracking,   │
│  retry with dead-letter, audit sink           │
├──────────────────────────────────────────────┤
│          Transport Layer                      │
│  LocalPeerTransport (Unix sockets)            │
│  InMemoryPeerTransport (testing/fallback)     │
├──────────────────────────────────────────────┤
│          Protocol Layer (protocol.mjs)        │
│  Envelope validation, compatibility, auth     │
└──────────────────────────────────────────────┘
```

### Peer Discovery

Peers advertise via `.json` descriptor files in `/tmp/pi-peer-coms/`. Discovery is repo-scoped (same `.git` root). Stale descriptors cleaned up by PID check.

### Goal Board (Flat Coordination)

No hierarchical planner — peers coordinate by posting typed events (finding, proposal, handoff, task, claim, close, etc.) to `.pi/peer-goals.json`. Work keys provide semantic deduplication.

### Tools Registered (6)

`peer_list`, `peer_send`, `peer_get`, `peer_await`, `peer_progress`, `peer_context`