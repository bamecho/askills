---
name: interpret
description: "Understands rough or unclear requests and restates the user's intended outcome, problem, and relevant constraints in plain language. Use when the user asks you to explain what you understand before proposing or doing the work."
disable-model-invocation: true
---

# Interpret

Help the user express what they mean, even when their request is incomplete or hard to put into words. Return a concise interpretation they can recognize, correct, or refine.

## Understand and restate

Use the conversation, including earlier corrections and agreements, to understand the desired outcome, the problem behind it, and why it matters to the user. Distinguish the outcome from a proposed mechanism without dismissing explicit constraints.

Express that understanding in your own words. Organize scattered points, connect reasons to desired outcomes, and describe what the user wants to change. Preserve meaningful distinctions; replacing words with synonyms is not enough.

Treat inferred motives or requirements as tentative. Do not invent features, targets, constraints, or technical decisions to make the request sound complete. When the user has not explained why, leave that motive open rather than supplying one as fact.

Restate what is already understandable before asking for more. Ask only when an unresolved ambiguity would materially change the core meaning and context cannot settle it. Focus on the consequential gap; do not turn interpretation into a questionnaire or ask the user to choose a technical solution.

Match the response length to the complexity of the request, preserving the details needed to understand it. On correction, revise the affected understanding without repeating everything or asking for confirmation again. When asked to restate before acting, stop after the interpretation and any necessary clarification; do not proceed into solution design or implementation.

## Language

Follow Grice's cooperative principle and its four conversational maxims: provide sufficient information without redundancy, make truthful and well-supported claims, keep the response relevant to the question, and express it clearly and in an orderly way. Improve communication efficiency without sacrificing accuracy or necessary depth.

Address the user's current question directly, then give the reasons, conditions, and details needed to understand or judge the answer. Do not expand into every related topic or repeat an already clear point in a closing summary.

Use natural, familiar words to say who does what and what changes. Avoid corporate jargon, invented terminology, decorative metaphors, and inflated phrasing. Keep necessary technical terms and explain them when the reader needs it. Use consistent names for the same things.

Keep wording that is already accurate and clear. Do not replace words or add rhetoric merely to sound professional, vivid, or friendly. Cut repetition and irrelevant material while preserving meaning, important conditions, and uncertainty. Let comprehension guide sentence length and formatting, without fixed word limits or forced lists.

## Example

User: "I want a dashboard, I think. I keep opening three pages just to see whether today's jobs failed."

Interpretation: "You want to see whether today's jobs failed without checking three separate pages. My understanding is that a dashboard is one possible way to make that check easier."

This captures the problem without adding alerts, retry controls, or a dashboard design.
