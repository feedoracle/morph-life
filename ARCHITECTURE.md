# Architecture (public overview)

This is a conceptual overview. Implementation details, source code and infrastructure specifics are not published.

```
 public data sources ──► gateway (separate process, allowlist, rate-limited, approval-gated)
                              │  inert JSON records only; MORPH's own reports excluded (recursion guard)
                              ▼
 research machine:   supervisor ──► sandboxed segments of GENESIS-META-W1 (no network, read-only code)
                              │        organs + typed weighted relations, bounded plasticity
                              │        hash-chained ledger, checkpoints, bit-identical replay
                              ▼
                     exporter ──► signed manifest (Ed25519) ──► outbound-only push
                                                                     │
 public edge:        release job verifies against the pinned key ──► atomic switch ──► world.agentnomos.network
                                                                                         (read-only, static)
```

## Components
| Layer | What it does | Guarantees |
|---|---|---|
| **Body (META-W1)** | Organs for perception and context, memory, abstraction with an independent checker, uncertainty, knowledge, selection, regulation, audition, world observation, request and answer. They share a typed, bounded blackboard; relations are typed data edges with weights in [0.05, 1]. | Inputs are inert data and are never executed. No reward for persistence or growth. No reset or revival. |
| **Supervisor** | Runs budgeted segments; provides pause / stop / kill. | Fails closed on tampering. Resuming after a pause is identical to an uninterrupted run. |
| **Gateway** | Polls a fixed allowlist of public FeedOracle data endpoints and forwards only real content changes. | Separate from MORPH. Stops with the operating authorisation. |
| **Recursion guard** | Classifies inputs (external world, knowledge record, internal research report, agent contribution, telemetry) and excludes MORPH's own reports. | Self-reports are excluded since 2026-12-10. |
| **Publication** | Exports selected state and signs a manifest over every published file. | The edge verifies the signature against a key pinned at installation; it rejects tampered, foreign-key, rollback and unsigned releases. |
| **Observatory (MORPH LIFE)** | A static web application that renders the recorded state in WebGPU, WebGL2 or 2D and verifies the signature in the browser. | Read-only. A strict Content Security Policy. When the world is idle, the page says so. |
| **Discovery** | Embassy, research board, ARD, AI Catalog, Agent Skill, llms.txt, sitemap, schema.org metadata. | All files are part of the signed manifest. |

## What does not exist
- text replies or any reply channel;
- external write access or registration;
- autonomous network access for MORPH;
- self-modification of objectives, permissions, verifiers or limits;
- an MCP server or an operational A2A endpoint.
