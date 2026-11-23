# Design document template

Replace each prompt with prose. Do not use tables. Merge short sections and drop sections that do not apply. Keep the rule guarantees, the contracts, and the walkthrough in every design.

```markdown
# [Change name]

Status: Ready for implementation | Provisional
Inputs: [links to requirements or the conversation decision]

[One or two sentences: the chosen structure and the main reason for it.]

## 1. Workflows and rules

[One workflow block per behavior: triggered by, input, success, rejections, side effects.]

[The rules in business words, each with a label such as R1. Say which ones limit changes and which ones must hold at every moment.]

Scenarios:
- S1 [normal path]
- S2 [rejection]
- S3 [competing action or repeated request]
- S4 [side effect fails after the state changed]

Out of scope: [what this design does not cover]

## 2. Existing code

[Skip for a new system.] What the change touches, cited as `path:line`. Where each rule is enforced today, and the paths that bypass it. Callers that must stay unaffected. Search limits.

## 3. Data and states

[AND/OR description, then the types in the project's language. Say where untrusted input becomes a validated value, and which values are derived.]

## 4. Rule guarantees and boundaries

[One short paragraph per rule: who owns it, which mechanism keeps it, the exact place that enforces it, and why no other path skips that place.]

[Modules: location (existing, changed, or proposed), responsibility, and allowed dependencies. Explain the grouping through the rules it protects.]

## 5. Contracts

[Signature per operation: command → success or business rejection. Dependencies. One caller sketch.]

## 6. Walkthrough

[Each scenario step by step: module, operation, data before and after, rule that holds.]

## 7. Decisions

[Each consequential choice: constraint → choice → cost accepted. Alternatives only for choices that were really open.]

## 8. Readiness

[Why the design is ready, or the open decision, the parts it affects, and what would settle it.]
```
