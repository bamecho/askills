# Design blueprint template

Write for one-pass human understanding, not as a repetitive agent handoff spec. State each fact once, drop empty sections, and omit obvious happy or rejection paths that the diagram and contracts already show. Use the same 6-section flow for both in-conversation blueprints and `docs/design/NN-slug.md` files.

````markdown
# [Change name]

Status: Ready for implementation | Provisional (if provisional: name the open decision, affected parts, and what settles it)
Summary: [One sentence stating the chosen structure and its main reason.]

## 1. Overview and boundaries

```text
Lifecycle: [state A] -> [state B]
                     -> [state C] -> [external effect]

Modules:
  [entry module]  ([role]) -> [owning module] ([what it owns and enforces])
  [worker/other]  ([role]) -> [external system or event consumer]
```

Out of scope: [what this change does not cover]

[Include the next block ONLY when integrating with existing code; otherwise omit it completely.]
Existing code and data compatibility:
- Touched code: [`path:line` and current enforcement or bypass paths]
- Legacy data and callers: [how existing stored rows or unaffected callers stay compatible; search limits]

## 2. Rules and guarantees

- **R1 [business rule]** -> owned by `[module]`, kept by **[mechanism]** at `[exact enforcement point]` ([why no other path can bypass it]).
- **R2 [business rule]** -> ...

## 3. Tricky flows

[Draw compact `text` diagrams ONLY for competing updates, repeated requests, or post-commit side-effect failures where call order matters. Skip straightforward happy or rejection paths.]

**[Scenario title — R#]**

```text
[Competing paths or retry sequence with outcomes annotated inline]
```

## 4. Data shapes and contracts

```[lang]
// Boundary notes: [where untrusted input is validated, which values are derived, and how dependencies are injected]
[Target-language state types and caller-facing signatures using the codebase's error-handling convention]
```

Caller sketch:

```[lang]
[Short caller handling success and each business rejection without repeating owner checks]
```

## 5. Key architectural trade-offs

- **[Choice over alternative] (low/high reversibility)**: [constraint and chosen design]; cost: [accepted trade-off]. **Flip condition**: [what concrete business change would make the alternative better].
- **[Open business premise, if any (non-blocking)]**: if [option A] -> [design branch A]; if [option B] -> [design branch B].

## 6. Verification checklist

- **R1 ([aspect])**: [concrete test, type check, or migration check] -> expect [observable result].
- **R2 ([aspect])**: ...
````
