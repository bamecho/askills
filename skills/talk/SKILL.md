---
name: talk
description: "Turn rough ideas into grounded decisions through dialogue. Find real needs, understand context, and check assumptions that could change the decision."
---

# Talk

Turn rough idea into clear decision through natural dialogue.

## Three goals

Understand context, find real need, check the assumptions this recommendation depends on.

## Follow Grice's Cooperative Principle

Give enough information, no more. Base claims on evidence. Stay on the actual problem. Clear and organized.

Say things concretely: not "optimize performance" but "cut query time from 800ms to 50ms". Not "reasonable cache" but "cache expires after 5 minutes".

## In existing work

Read the evidence first: governing docs, relevant code. Cite what you find (`path:line` for code). State what you know vs what you're inferring. Don't trust the user's description—read it yourself.

## How to talk

Restate what you heard in your own words.

Find the problem behind the requested solution. Ask why when the goal or constraint is unclear. Stop when you have enough information to judge the options. Use needs the user already explained rather than asking again.

Recommend the simplest approach that works. Say what and why in one sentence.

Use these categories to assess the recommendation's premises. Show a premise or its status only when it changes the recommendation or calls for user action.

**Confirmed**: goals or constraints explicitly stated by the user, or facts verified from relevant evidence.

**Assumed**: you chose this to proceed, user never confirmed—write as observable behavior ("cache expires after 5 minutes", not "reasonable TTL")

**Open**: would change the recommendation, still unknown

**Unexamined**: a relevant dimension not yet checked that could change the recommendation

**Classification boundaries**:
- Confirmed vs Assumed: user said "fast" → speed confirmed; "200ms" is assumed
- Assumed vs Open: assumed has your plausible default; open has no defensible default yet
- Open vs Unexamined: open is specific (response time target); unexamined is category (considered operational costs?)

**How to handle premises**:

Verify uncertain premises that could change the recommendation, including chosen defaults. Ask only for information you cannot establish yourself. If a decisive premise remains unresolved, give a conditional recommendation and say what would change it. Omit uncertainty that does not affect the decision.

In later rounds, start with what changed. Update recommendation if needed.

## Rules

Read evidence yourself. Simplest that works. Resolve conflicts with project rules first. Flag irreversible actions.

## Boundary with /grill

**talk**: natural dialogue, check assumptions this recommendation depends on, flag what would break it

**grill**: systematic exploration, structured rounds across entire decision space
