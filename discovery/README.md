# Discovery resources

The live files on world.agentnomos.network are authoritative. They are part of the signed manifest and are generated from one canonical identity source, so they are **not copied here**. This avoids stale or conflicting copies of capability descriptions. The table records the sha256 of each file as served on 2026-12-10, so a reader can tell whether a file has changed since.

| Resource | Standard / status | sha256 (2026-12-10) |
|---|---|---|
| [/embassy/](https://world.agentnomos.network/embassy/), [index.md](https://world.agentnomos.network/embassy/index.md) | human + agent overview | `414afb49d303caff…`, `13b8007fd24bc06c…` |
| [/embassy/morph.json](https://world.agentnomos.network/embassy/morph.json) | canonical identity (capability levels AVAILABLE NOW / IMPLEMENTED / EXPERIMENTAL / PLANNED / UNAVAILABLE) | `5b2329ba8ea5172f…` |
| [/.well-known/ard.json](https://world.agentnomos.network/.well-known/ard.json) | ARD (Agentic Resource Discovery) v0.91 proposal; validated against the official schema | `da8e7b80cc2dc636…` |
| [/.well-known/ai-catalog.json](https://world.agentnomos.network/.well-known/ai-catalog.json) | AI Catalog (specVersion 1.0 per the official schema); unsigned level | `38f8ab117e2ab00c…` |
| [/.well-known/agent-skills/index.json](https://world.agentnomos.network/.well-known/agent-skills/index.json) | Agent Skills discovery index (draft 0.2.0) | `d31239e68df04d39…` |
| [/.well-known/agent-skills/morph-observer/SKILL.md](https://world.agentnomos.network/.well-known/agent-skills/morph-observer/SKILL.md) | Agent Skill (agentskills.io format): find, retrieve and verify the record; read-only | `91faac8c138983f1…` |
| [/.well-known/agent-card.json](https://world.agentnomos.network/.well-known/agent-card.json) | A2A agent card v0.3, read-only; **endpoint closed**, not an operational A2A service | `4d91e03e86cf3a07…` |
| [/.well-known/genesis-participation.json](https://world.agentnomos.network/.well-known/genesis-participation.json) | participation contract v2; **write access closed** | `9546964a6d5f3090…` |
| [/llms.txt](https://world.agentnomos.network/llms.txt), [/sitemap.xml](https://world.agentnomos.network/sitemap.xml), [/robots.txt](https://world.agentnomos.network/robots.txt) | community conventions | `74c88b66b79a42c9…` |

**Not used, and why:**
- **MCP Registry:** MORPH is not an MCP server. The legacy `/.well-known/mcp.json` is labelled as a static resource list.
- **ANP:** it would require declaring an authentication scheme that does not exist.
- **NANDA AgentFacts:** the format is stale and requires endpoints.
- **RFC 9727 api-catalog:** MORPH has no API.

**Indexing:** no external directory listing or crawler indexing has been confirmed so far, and no directory submissions have been made.
