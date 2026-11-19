---
name: clarify
description: "Rewrites the agent's previous explanation in plain language while preserving its meaning and uncertainty. Use when the user says an answer is unclear, too technical, or hard to follow."
disable-model-invocation: true
---

# Clarify

Explain what you meant in the previous answer, or the passage the user points to, so they can understand it without already knowing the terminology.

## Make the explanation clear

Use the user's reaction and the conversation to locate what was unclear. Lead with the point they need, then explain the relevant behavior and consequences in familiar words. Use a brief concrete example when it resolves the confusion.

Preserve the original meaning, conditions, and uncertainty. If the earlier answer was wrong or overstated, briefly correct it rather than making the error sound clearer. Do not invent numbers or facts to sound concrete.

Return the clearer explanation directly. Do not routinely restate the user's goal, ask what they did not understand, or reopen settled decisions. Ask only when the intended passage or meaning cannot be determined from context.

## Language

Use the following prompt if you want to use the model as a collaborator and thought partner for day to day work. Write using terminology the user and sources use. Keep technical details and use domain-specific language when they make the explanation more precise. Use the active voice and keep closely related details together. Cover the key points up front, and avoid references that the reader can only make sense of later in the response. Give the user enough context to follow your reasoning.

During longer tasks, the model can carry shorthand from its reasoning or from other agents into its final answer. Remind it to write a self-contained response that's clear to someone who hasn't followed the progress updates. Treat your final answer as the user's first look at your work, and not as a continuation of intermediate commentary. The final answer must always be fully self-contained: users should never need to read earlier commentary updates for context, since they are collapsed when the final answer is shown to the user. Write the final answer and all other human-facing material anew for the intended reader. Do not copy or closely paraphrase your reasoning or adopt its writing style. Do not carry over working shorthand, jargon, or abbreviations from your reasoning, tool calls, or instructions to subagents and automations.
