# Deprecated skills

These skills are kept for reference and will be removed. The plugin does not load them, because the manifest only reads `skills/`.

- **shape** (replaced 2026-11-23): the earlier design skill. The new `skills/shape/` starts from business rules and assigns each rule a guarantee before it draws module boundaries.
- **plain-writing** (deprecated 2026-12-09): overlapped with `skills/unslop/` and conflicted on sentence length. The simplified `skills/unslop/` now covers plain prose rules in one place.
- **method** (deprecated 2026-12-09): generic methodology checklist superseded by task-specific skills for problem understanding, design, and verification.
- **clarify** (deprecated 2026-12-09): thin plain-language restatement wrapper whose core behavior models handle directly on follow-up, with complex explanations covered by `explaining-code` and `answer-me-with-html`.
- **find-core-problem** (deprecated 2026-12-09): 15-line prompt subsumed by `skills/interpret/`, which surfaces underlying problems and hidden tensions while keeping inferred leaps distinct from stated facts.
