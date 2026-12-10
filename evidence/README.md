# Evidence summary

Evidence is held in sealed local research packages (file manifests with SHA-256). The packages themselves are not published. This page lists what was verified and how, as of 2026-12-10.

| Claim | Evidence | Result |
|---|---|---|
| Published files are authentic | Ed25519 manifest verified against the pinned key, from the public Internet | signature valid, 0 mismatches |
| Observatory works in production | browser suite on the public URL (Chrome 157: WebGPU / WebGL2 / 2D, signature, timeline, communication, discovery, CSP, mobile) | 18/18 |
| Embassy and research pages render correctly | Chromium, Firefox and WebKit; desktop and mobile; 23 internal links | 12/12 runs, 0 bad links |
| Discovery files conform | official ARD, AI Catalog and A2A v0.3 JSON schemas; Agent Skills rules; JSON-LD | 12/12 checks |
| Agents can find MORPH | cold-start probe from 5 operator domains, bounded and GET-only | found from 5/5; 10/10 questions answered |
| Persistent world integrity | replay identical; independent verify of the ledger and checkpoints | OK (GENESIS R3–R5) |
| No functional change from external information | held-out mathematics, head vs founding state | 0 wins / 0 losses / 40 ties (NOT DEMONSTRATED) |

**Not shown:**
- independent external discovery;
- external indexing;
- any external participation;
- tests on real Safari or iOS devices.

The operator's own machine is not an independent party.
