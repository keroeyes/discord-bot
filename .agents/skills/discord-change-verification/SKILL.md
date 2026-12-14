---
name: discord-change-verification
description: Verify Discord bot changes, dependency upgrades, provider compatibility, regression tests and deployment evidence.
---

# discord-change-verification

Read AGENTS.md, CONSTRAINTS.md, README.md and affected source/tests. Record base revision, observed issue, scope, acceptance criteria and rollback. For behavior changes reproduce with synthetic fixtures; preserve assertions and optional defaults. Run python -m unittest discover -s tests -v; for evaluation or observability changes also run the applicable evals, answer_evals and observability checks documented in the repository; for devtools changes run its documented tests. Inspect Windows and Ubuntu CI when applicable. Review final diff against each requirement separately. Report source, local checks, CI, merge, deployment and end-to-end delivery independently; never infer recovery from CI. Documentation-only changes need content review. Do not run live paid checks without authorization.
