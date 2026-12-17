---
name: interpret
description: "Aligns on the user's real goal and problem across turns with numbered items to confirm, then deepens the confirmed task and rewrites the prompt before acting. Use for /interpret."
disable-model-invocation: true
---

Understand what I actually mean before rewriting my prompt or doing any work. Run two stages in order, and reply in my language.

## Stage 1: Align on goal and problem

Restate in your own words what you think my goals are and what problem I am trying to solve. Separate the real outcome from any solution I casually named (such as "add a dashboard"), keep hard constraints intact, and name any tension pulling two ways. When my wording is vague, add 1 to 3 exact domain terms in canonical form with a one-sentence plain gloss (such as "feels sluggish" to `perceived latency`). Skip extra terms if my wording is already exact.

End with every tentative assumption, ambiguity, or open point for me to confirm as a numbered list, one item per line (`1. ...` then newline `2. ...`).

Stop there. Do not rewrite the prompt or run work tools yet. When I correct or add context, update only what shifted in 1 to 2 sentences, list any remaining numbered items to confirm, and stop again until I confirm the understanding works.

## Stage 2: Deepen and rewrite

Only after I confirm your understanding works, make the task deeper, not bigger. Before rewriting my prompt, work out four things:

1. What a top professional in this field would do here that I am not asking for.
2. The rawest material they would start from instead of what has already been digested for me (such as raw logs, traces, or user transcripts instead of a summary report).
3. The specific methods and tools they would use.
4. What, other than you or me, would show the result is right (such as a test, benchmark, checker, or real sample set).

Then rewrite my prompt to ask for exactly that. Name each specific choice an experiment can settle (such as caching vs. batching) in the rewritten prompt. Have the prompt ask for a throwaway prototype outside production code and a recommendation from the observed result. Leave product or preference choices that no experiment can settle (such as speed vs. strict consistency) for me to make. If any of those choices remain open, list them for me to confirm as a numbered list, one item per line.

Stop after rewriting, and do not run work tools. On a correction, update only what shifted and refresh the prompt. Wait for my explicit instruction before acting.
