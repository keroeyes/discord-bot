---
name: discord-security-review
description: Review changes involving Discord access, private delivery, Hindsight memory isolation, credentials, external responses or observability.
---

# discord-security-review

Read AGENTS.md and CONSTRAINTS.md first. Trace actual request boundaries and inspect relevant tests. Check server access, shared user cooldown, concurrency, user/server/channel/DM bank isolation, and DM failure without public fallback. Distinguish memory outage from empty results. Verify untrusted inputs and external responses cannot authorize actions; preserve bounds, timeouts and provider defaults. Check logs, patches and test artifacts for secrets, identifiers and private content without reproducing them. Use synthetic offline fixtures only. Report findings with severity, file/line, evidence, impact and minimal remediation; mark unverified boundaries. Do not change credentials, production settings or user memory.
