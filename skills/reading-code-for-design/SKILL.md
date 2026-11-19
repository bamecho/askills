---
name: reading-code-for-design
description: "Guides the reader through existing code to judge where a feature or rule belongs. Use before approving an implementation plan or merging a diff, when the reader needs to see the current behavior, ownership, and callers behind a design, an abstraction, or a change."
---

# Reading code for design

Help the reader form a design judgment from code they can inspect. Start with one behavior they recognize, follow it through the existing implementation, and use what you find to explain the change.

The reader may approve plans and merge diffs without having read the surrounding code. Aim to leave them able to judge two things themselves: how a requirement turns into a rule placed in the code, and how the part of the system around the change is organized.

Work in the conversation and in the user's language. Keep the walkthrough and its source links together. Write a design document if the user asks for one. Treat implementation as a separate request.

## Write for a reader new to the codebase

Use plain words. When a term such as caller, boundary, or contract carries the point, say what it means in this code the first time it appears. Keep each step to what the reader needs in order to open the linked source and see the claim for themselves. Prefer one traced case over a broad survey.

## Follow one existing case

1. State a concrete action or event, the starting data or state, and what someone can observe today. State the requested change to that case. If the feature is new, start with an existing behavior that supplies its entry point, data, or integration boundary.
2. Turn the request into the rule or responsibility it adds, such as "reject a duplicate ID before any write" or "show only active items on this screen". The kind of rule decides where to look next.
3. Find the real entry point. Follow the input to the code that makes the relevant decision, then to the result, write, or external effect. Distinguish what the code shows from what you observed by running it. Name assumptions or gaps that could change the judgment.
4. Give the reader a path they can follow. Link the relevant file and line or symbol at each important step. Say what to look for there, what data enters or leaves, and why the next step matters. Use a short call path or a small excerpt when it makes the source easier to read.

## Read past the edited lines

Follow the calls and data just far enough to answer the design question. Find who decides whether an action is accepted, who performs the effect, and which callers rely on those rules. Read unchanged code when it provides an answer. A rule about what appears on a screen may belong to the screen. A rule about which records may be written may need to cover every entry point that writes them.

Trace a second path when it could change the decision. Pick a caller, failure, or input that exercises a meaningful difference. Confirm that seemingly shared paths reach the same decision or effect. Stop expanding when the evidence explains where the change belongs and what it could affect. State any search limit that affects that conclusion.

## Judge the change in the same case

Use the current path to show where the new behavior belongs. Explain what that code should decide, what the caller supplies, and what result the caller can rely on. When the proposed structure is hard to picture, show a small caller sketch using the same case. Mark proposed code and behavior clearly.

For a meaningful boundary choice, walk the same case through the simplest plausible change and the proposed structure. Show which callers each choice covers, which code would need to change together, and what new dependency or coordination it introduces. Keep an existing operation or a local function when it meets the need. Explain the condition that would justify adding an abstraction when that is the decision at issue.

## Use the judgment in review

Fit the walkthrough to where the reader is in their work:

- **Before approving a plan**, check that the plan places the rule where every relevant path passes through it, and name what the plan leaves unaddressed.
- **Before merging a diff**, trace the same case through both versions. Check the unchanged callers and contracts that the change relies on.

Give the reader a place to look and something specific to check. Pair an observable case with the responsibility that should enforce it. Name a sign in the code that would challenge the design, such as a second caller bypassing the rule or a caller handling details that should belong to the shared operation. Use test results as evidence for the cases they cover. Label a check as proposed until it runs.

## Close with what the reader now knows

End with a few lines on the part of the system the walkthrough covered: the entry points, the operation that owns the rule, and the callers that depend on it. State the lesson that carries over to similar changes, such as "a rule about written records belongs where every writer passes". Keep it short enough to reread before the next task in this area.

## Practice mode

Use practice mode only when the user asks for it, for example "practice mode" or "let me guess first". Otherwise give the walkthrough without questions.

In practice mode, before showing your answer at a checkpoint, ask one short question the reader can answer in a sentence, then wait:

- Before approving a plan: "Where do you think this rule should go?"
- Before merging a diff: "Besides the code you changed, what else could this affect?"

Ask only when the change involves where a rule belongs or what it affects. Skip trivial edits such as copy or formatting changes. After the reader answers, give the walkthrough and compare it with their answer. Say what their guess got right, which code it missed, and what to look for next time. Treat a wrong guess as the useful part of the exercise. If the reader says "skip", give the walkthrough directly.

## Example

Suppose an edit form and a bulk import both write customer records. A request to reject duplicate customer IDs applies to both. The rule is about which records may be written, so start with the edit form and show the call that writes a record. Then follow import far enough to see whether it reaches that same call.

If both reach one write operation, a check in the form covers form submissions. A form check leaves imports able to write the same ID. A guarantee at the shared write boundary can cover both callers. If simultaneous writes are possible, follow the write to the point that can enforce uniqueness across both attempts.

For review, point to that enforcement and check what each caller does when it encounters a duplicate. A diff that only adds form validation leaves a path to the same write. In a real walkthrough, cite the calls and the enforcement site that support those claims.

In practice mode, the reader might first answer "in the edit form". The comparison then shows the import path reaching the same write, and the carry-over lesson is to look for every writer before placing a rule about written records.
