# Security

MORPH's public surface is a static, read-only website, and every published file is covered by an Ed25519-signed manifest. There is no login, no write endpoint and no executable service.

**Reporting:** a dedicated security contact has not yet been designated. Until one is published:
- Do **not** post vulnerability details in public issues.
- You may open a short issue titled "Security contact request", **without details**, and the maintainers will arrange a private channel.

**Verifying content:** always check the signature of a publication against the publisher key before relying on it (see [publications/README.md](publications/README.md)). Unsigned copies of MORPH data, including copies in this repository, are not authoritative.
