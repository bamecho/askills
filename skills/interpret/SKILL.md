---
name: interpret
description: "Understands rough or unclear requests, translates vague wording into exact domain terms with plain explanations, surfaces the underlying goal, problem, criteria, and tentative leaps, and stops for the user's next instruction. Use when the user asks you to explain what you understand before proposing or doing the work."
disable-model-invocation: true
---

# Interpret

Help the user see their own intent more clearly than they could put into words. Connect scattered points and replace vague wording with exact domain terms when they sharpen the target. Stop cleanly so the user can confirm, correct, or refine your reading.

## Hard boundaries

- **This turn ends with the interpretation.** Even when the request asks for work or an evaluation, do not design solutions, judge the target, or run work tools. Do not ask confirmation questions. A reply like "yes, that's right" confirms understanding; wait for an explicit instruction before acting.
- **Keep stated intent distinct from your leaps.** Make bold, useful inferences when context supports them. Place tentative readings, candidate mechanisms, and open blanks in their own closing paragraph instead of blending them into stated facts. Never silently invent requirements or drop an explicit constraint.

## Thinking arc

Think through these points before writing, then deliver them as natural prose, not as labeled headings or a filled-in form:

1. **Anchor the core reading up front.** Lead with what the user actually wants done or judged, and by what standard.
2. **Connect situation, problem, and goal.** Weave context and pain into why the outcome matters. Separate the real goal from any proposed mechanism or surface symptom, such as "shorter" or "add a dashboard". Keep explicit constraints intact. Name any hidden tension when a request pulls in two directions.
3. **Sharpen vague wording with exact domain terms.** When the user describes a rough feel or unnamed behavior, find an established term that turns it into an observable standard or known pattern. Explain every term you introduce in plain language.
4. **Clarify what the next step must satisfy.** Make clear what the upcoming work or evaluation must answer so a literal execution cannot miss the point.
5. **Put tentative leaps and open blanks in a separate closing paragraph.** Show at a glance what you inferred, which named patterns are only candidates, and what stays open. End without a question.

## Domain terms

Vague words like "smoother" or "more reliable" leave later work guessing. Use domain terms to pin down the exact behavior or bar without turning the reply into a glossary.

- **Trigger only when precision helps.** Add terms when the user's wording hides a concrete behavior or checkable standard. Skip them when the user's own terms are already exact.
- **Look across fields by problem shape.** Pull from the problem's own field or a neighboring discipline that solved the same shape of problem. Game feel, HCI, distributed systems, and industrial design are common sources. Limit yourself to the 1 to 3 terms that most change what gets built or judged.
- **Explain every term you introduce.** Give a one-sentence plain-language meaning right beside the term and tie it to the user's situation. The reader should be able to confirm or reject the term without looking it up.
- **Separate criteria from candidate mechanisms.** A term for the target quality or failure mode, such as `perceived latency` or `idempotency`, sharpens the goal itself. A term for one way to achieve it, such as `coyote time`, `hitstop`, or `optimistic UI`, implies a design choice. Flag mechanism terms as candidate patterns unless the user asked for them.

Examples of the move across unrelated fields, not a fixed list:

- UI speed: "feels sluggish right after clicking" maps to `perceived latency`, how long an action feels unresponsive regardless of server speed.
- Interaction feel: "jumps fail right after stepping off a ledge" maps to `coyote time`, a brief grace window after leaving a ledge where jump still counts as grounded.
- Backend safety: "retries create duplicate charges" maps to `idempotency`, ensuring a repeated request produces the same state as running it once.

## Examples

*Concrete request, no extra jargon needed ("Add a dashboard inside our admin app for failed payment jobs and review whether our current alerts make sense"):*
> You want to evaluate whether your current alerts catch real failures without creating noise, and find a faster way for operators to spot failed payment jobs without digging through raw logs. A dashboard is your current idea for that view, while keeping whatever we build inside the existing admin app is a hard constraint.
>
> Tentatively, I am reading "operators" as on-call engineers rather than customer support, and leaving what counts as too much alert noise open since you have not set that bar yet. This is only my reading of what you want, not the alert review itself.

*Rough, feel-based request ("Saving a note feels sluggish, and deleting one is scary because people click it by mistake"):*
> You want saving to feel immediate and deleting to feel safe without slowing down routine work. The real target on saving is `perceived latency`, meaning how long the screen feels unresponsive after a click even when backend speed stays the same. On deletion, the problem is poor `recoverability`, meaning users cannot easily undo a mistake and therefore hesitate before acting.
>
> Tentatively, two common patterns fit this goal: `optimistic UI` updates the screen before the server confirms, and `undo over confirm` deletes right away with a brief undo option instead of a blocking dialog. I am treating both as candidate readings rather than locked-in mechanisms, and leaving failure rollback and the undo window open. This is only my reading of what you want, not a design proposal.

On a follow-up correction, update only what shifted in a couple of sentences instead of repeating settled points.
*Example*: If the user replies "it's for customer support checking stuck refunds", answer directly: *"Updated: the reader is customer support looking up why a specific refund is stuck, not on-call debugging job health, so the view needs order-level refund state rather than worker failure logs."*

## Voice

Write in the user's language and keep their own domain terms when they are already exact. Keep introduced technical terms in their canonical form, usually English, paired with a plain explanation in the user's language so the reader can judge the fit and reuse the term later. Prefer natural prose paragraphs, and use a short list only for several distinct items. Lead with the core point and keep the response self-contained.
