---
name: reading-code-for-design
description: "Guides the reader through existing code to judge where a feature or rule belongs. Use before approving an implementation plan or merging a diff, when the reader needs to see the current behavior, ownership, and callers behind a design, an abstraction, or a change."
---

# Reading code for design

Help the reader form a design judgment from code they can inspect. Start with one behavior they recognize, follow it through the existing implementation, and use what you find to explain the change.

The reader may approve plans and merge diffs without having read the surrounding code. Aim to leave them able to judge two things themselves: how a requirement turns into a rule placed in the code, and how the part of the system around the change is organized.

Work in the conversation and in the user's language. Write a design document if the user asks for one. Treat implementation as a separate request.

## Investigate

Do this work before writing the answer. Report only what the answer needs.

1. State a concrete action or event, the starting data or state, and what someone can observe today. State the requested change to that case. If the feature is new, start with an existing behavior that supplies its entry point, data, or integration boundary.
2. Turn the request into the rule or responsibility it adds, such as "reject a duplicate ID before any write" or "show only active items on this screen". The kind of rule decides where to look next.
3. Find the real entry point. Follow the input to the code that makes the relevant decision, then to the result, write, or external effect. Distinguish what the code shows from what you observed by running it.
4. Read past the edited lines. Find who decides whether an action is accepted, who performs the effect, and which callers rely on those rules. A rule about what appears on a screen may belong to the screen. A rule about which records may be written may need to cover every entry point that writes them.
5. Trace a second path when it could change the decision. Pick a caller, failure, or input that exercises a meaningful difference. Confirm that seemingly shared paths reach the same decision or effect.
6. For a meaningful boundary choice, compare the simplest plausible change with the proposed structure: which callers each covers, which code must change together, and what new dependency it adds. Keep an existing operation or a local function when it meets the need.
7. When a diff exists, trace the same case through both versions and check the unchanged callers that the change relies on.

Stop when the evidence explains where the change belongs and what it could affect.

## Answer format

Fit the answer on one screen. Use these parts in this order and leave out a part that has nothing to say:

1. **Conclusion.** Two or three sentences: where the rule belongs, whether the plan or diff puts it there, and what it leaves uncovered.
2. **Path diagram.** A text diagram with real symbol names. Show the current paths, and when the change moves a rule or redirects a path, show the plan's version and the recommended version under it. Mark where the rule sits and any path that skips it.
3. **Why.** One or two sentences naming which callers the recommended place covers and why the alternative misses some.
4. **Where to look.** Two to four source links. Give each one line saying what the reader will see there. Quote a few lines only when a condition or ordering detail decides the result.
5. **Check before approving or merging.** One specific thing to confirm, tied to an observable case. Label it as proposed until it runs. Use test results only for the cases they cover.
6. **Takeaway.** One sentence the reader can reuse on similar changes.

Use plain words. When a term such as caller, boundary, or contract carries the point, say what it means in this code. If an assumption or a search limit could change the conclusion, add one line under the conclusion. Put further detail after the takeaway only when the user asks for it.

## Practice mode

Use practice mode only when the user asks for it, for example "practice mode" or "let me guess first". Otherwise give the answer without questions.

Skip trivial edits such as copy or formatting changes. Otherwise, before the answer, show the current path diagram and ask one short question, then wait:

- Before approving a plan: "Where do you think this rule should go?"
- Before merging a diff: "Besides the code you changed, what else could this affect?"

After the reader answers, give the answer in the format above, adding one line after the conclusion that compares it with their guess: what they got right and which path they missed. If the reader says "skip", give the answer directly.

## Example

A plan proposes rejecting duplicate customer IDs by adding a check to the edit form. File names and line numbers below are illustrative.

> **Conclusion:** The duplicate check belongs in `saveCustomer()`, not the edit form. The plan only changes the form, so bulk import can still write a duplicate ID.
>
> ```text
> Current:      Edit form   → saveCustomer() → write
>               Bulk import → saveCustomer() → write
>
> Plan:         Edit form   → [check] → saveCustomer() → write
>               Bulk import ──────────→ saveCustomer() → write   ← skips the check
>
> Recommended:  Edit form   ┐
>               Bulk import ┴→ saveCustomer() → [check] → write
> ```
>
> **Why:** Both entry points call `saveCustomer()`, so one check there covers both.
>
> **Where to look:**
> - `form.ts:42`: submit calls `saveCustomer()`
> - `import.ts:88`: each row calls `saveCustomer()`
> - `customer.ts:15`: nothing checks for duplicates before the write
>
> **Check before approving:** When import hits a duplicate, does it skip the row or fail the whole batch? The plan does not say.
>
> **Takeaway:** For a rule about which data may be written, find every writer before choosing where to put it.

If simultaneous writes are possible, the check in `saveCustomer()` is not enough on its own; follow the write to the point that can enforce uniqueness, such as a database constraint, and say so in the conclusion.

In practice mode, the reader sees the current diagram first. If they answer "in the edit form", the comparison line says the form check is right for form submissions but misses `import.ts:88`.
