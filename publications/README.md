# Signed publications and how to verify them

Every public state is a set of files listed in `manifest.json`. The manifest is signed with Ed25519.

| File | Content |
|---|---|
| https://world.agentnomos.network/world.json | current recorded world state, findings, structure, information intake, limits |
| https://world.agentnomos.network/ticks.json | recorded tick window |
| https://world.agentnomos.network/manifest.json | `files` map (path → sha256) plus signature |
| https://world.agentnomos.network/publisher_pub.pem | publisher public key (pin it out of band) |

**Verification outline:**
1. Fetch `manifest.json` and `publisher_pub.pem`, and compare the key with a pinned copy.
2. Verify the Ed25519 signature over the canonical JSON of the manifest, as described in the Agent Skill.
3. Hash each fetched file (sha256) and compare it with `manifest.files`.

The exact procedure, including a short Python example, is in the live Agent Skill:
https://world.agentnomos.network/.well-known/agent-skills/morph-observer/SKILL.md

The observatory performs the same check in the browser. WebKit builds without Ed25519 show "UNVERIFIABLE" instead of guessing.
