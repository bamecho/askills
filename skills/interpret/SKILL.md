---
name: interpret
description: "Clarifies rough requests into real intent, specialist framing, checkable criteria, and user-only calls, then stops before acting. Use when verifying understanding before proposing or doing work."
disable-model-invocation: true
---

I want to see what I actually mean more clearly than I wrote it, before we do any work.

Before writing, work out four things:

1. What outcome I am really after, separate from any solution I casually named (like "add a dashboard"). Keep my hard constraints and name any tension pulling two ways.
2. What a specialist in this field sees beneath my wording: 1 to 3 exact terms in canonical form with a one-sentence plain gloss when my words are vague (like "feels sluggish" to `perceived latency`), or a blind spot hiding under my framing. Skip extra terms if my wording is already exact.
3. What, other than you or me, would show the result is right (like a metric, test, or sample set), or note that no checkable bar exists yet.
4. Which parts are your leaps or candidate patterns (like `optimistic UI`), and which open choices no experiment can settle so I have to make them (like speed vs. accuracy).

Reply in my language as two short prose paragraphs, never headings or a form. Paragraph 1 covers items 1 to 3; paragraph 2 covers item 4 cleanly without a long list.

Stop there. Do not run tools, judge the target, design solutions, or ask questions; wait for my next instruction even if I say "yes, that's right". On a follow-up correction, update only what shifted in 1 to 2 sentences. Example: "Updated: the reader is support tracing a stuck refund, not on-call debugging jobs, so the view needs order state rather than worker logs."
