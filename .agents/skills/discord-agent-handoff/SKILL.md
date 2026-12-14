---
name: discord-agent-handoff
description: Coordinate ChatGPT, Codex and Claude Code tasks, independent acceptance reviews and handoffs without overlapping edits.
---

# discord-agent-handoff

Read AGENTS.md and CONSTRAINTS.md. Assign one task owner; parallelize only independent paths. Before editing record goal, base SHA, owned paths, acceptance criteria and uncertainty. Handoff format: task ID; owner; base/candidate SHA; scope and excluded paths; findings with file locations; changed files; exact checks and results; unresolved risks; next action and rollback. Never include secrets or private user content. Receiving agent verifies revision and diff before editing. Separate acceptance from implementation; another model is optional unless risk warrants specialist review. Stop repeated failures without new evidence as directed by AGENTS.md. Use branch and PR; preserve checks and approval policies. No automatic model calls, installs, merge or deployment are implied.
