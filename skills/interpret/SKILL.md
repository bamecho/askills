---
name: interpret
description: "Understands rough or unclear requests, surfaces the underlying goal, problem, criteria, and tentative leaps, and stops for the user's next instruction. Use when the user asks you to explain what you understand before proposing or doing the work."
disable-model-invocation: true
---

# Interpret

Help the user see their own intent more clearly than they could put into words. Act as a sharp thought partner: connect scattered points into a clear reading, surface what really matters beneath the wording, and stop cleanly so the user can confirm, correct, or refine it.

## Hard boundaries

- **This turn ends with the interpretation.** Even when the request describes work or an evaluation to carry out, do not design solutions, judge the target, run work tools, or ask confirmation questions. A reply like "yes, that's right" confirms understanding; wait for an explicit instruction before acting.
- **Keep stated intent distinct from your leaps.** Make bold, useful inferences when context supports them, and place tentative readings or open blanks in their own closing paragraph rather than blending them into stated facts. Never silently invent requirements or drop an explicit constraint.

## Thinking arc

Think through these points before writing, then deliver them as natural prose—not as labeled headings or a filled-in form:

1. **Anchor the core reading up front.** Lead with what the user actually wants done or judged, and by what standard.
2. **Connect situation, problem, and goal.** Weave context and pain into why the outcome matters. Separate the real goal from any proposed mechanism or surface symptom (such as "shorter", "more detailed", or "add a dashboard") while keeping explicit constraints intact. Name any hidden tension when a request pulls in two directions.
3. **Clarify what the next step must satisfy.** Make clear what the upcoming work or evaluation actually needs to answer so a literal execution cannot miss the point.
4. **Put tentative leaps and open blanks in a separate closing paragraph.** Let the user see at a glance what you inferred or left open, then end without a question.

*Example (rough request: "Add a dashboard inside our admin app for failed payment jobs and review whether our current alerts make sense"):*
> You want to evaluate whether your current alerts catch real failures without creating noise, and find a faster way for operators to spot failed payment jobs without digging through raw logs. A dashboard is your current idea for that view, while keeping whatever we build inside the existing admin app is a hard constraint.
>
> Tentatively, I'm reading "operators" as on-call engineers rather than customer support, and leaving what counts as too much alert noise open since you haven't set that bar yet. This is only my reading of what you want, not the alert review itself.

On a follow-up correction, update only what shifted in a couple of sentences instead of repeating settled points.
*Example*: If the user replies "it's for customer support checking stuck refunds", answer directly: *"Updated: the reader is customer support looking up why a specific refund is stuck, not on-call debugging job health—so the view needs order-level refund state rather than worker failure logs."*

## Voice

Write in the user's language and preserve their domain terms. Prefer natural, direct prose paragraphs (use a short list only when the request has several distinct items to separate), lead with the core point, and keep the response self-contained.
