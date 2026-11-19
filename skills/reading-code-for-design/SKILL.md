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

## Walk the reader through the code

When the walkthrough visits several places, open with a one-line reading route. Use Markdown links separated by `→`. Give each link a short label that says what to look for and points to the relevant line or symbol. Add a second short route when another path changes the judgment.

Introduce one concrete case and the decision it raises. Start the walkthrough at the first stop and explain the current behavior in reading order.

Use short paragraphs or a short sequence of steps. At each step, name the function or condition to read, explain what it does with the example, and show why it leads to the next step. Put the source link next to the explanation. Bring in an unchanged caller when it changes the judgment. Explain terms through what the code does.

Once the reader has the evidence, explain how it supports the design or review judgment. Follow the same example through the proposed change so the reader can see the effect. Give one concrete check in the diff or one observable case to run. Say which checks you ran and what they showed. Mention an assumption or search limit where it affects the judgment.

Use prose by default. Let the case determine the length and headings. Include a diagram or quote code when the user asks for it.

## Practice mode

Use practice mode only when the user asks for it, for example "practice mode" or "let me guess first". Otherwise give the answer without questions.

Skip trivial edits such as copy or formatting changes. Walk the reader through the current code and give the relevant source links. Pause before the design or review judgment. Ask one short question they can answer from the code, then wait.

- Before approving a plan: "Where do you think this rule should go?"
- Before merging a diff: "Besides the code you changed, what else could this affect?"

After the reader answers, continue the walkthrough from that point. Explain which code supports their answer or leads to a different judgment. If the reader says "skip", continue directly.

## Example

A customer application creates records through a form and a bulk importer. A plan adds a duplicate ID check to the form. The file names and line numbers are illustrative.

> **Reading route** Read the form handler (`form.ts:42`) → Check the bulk importer (`import.ts:88`) → Find the shared write (`customer.ts:15`)
>
> Suppose customer ID `42` already exists. Start at the form's submit handler. It passes the new record to `saveCustomer()`. Next, read the import loop to see how a row gets saved.
>
> The importer calls `saveCustomer()` for each row. A row with ID `42` can reach that call even if the form rejects the same ID. Follow `saveCustomer()` to the write that both paths use.
>
> Enforce uniqueness at that shared write so both paths obey the rule. To check the implementation, import a row with ID `42`. The row should be rejected and the existing record should remain intact.

In practice mode, pause after the reader has followed both callers. Ask where the duplicate ID rule would cover both paths.
