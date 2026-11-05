---
name: interpret
description: "Understands rough or unclear requests, restates the user's intended outcome, problem, and relevant constraints, and stops for the user's next instruction. Use when the user asks you to explain what you understand before proposing or doing the work."
disable-model-invocation: true
---

# Interpret

Help the user express what they mean, even when their request is incomplete or hard to put into words. Return a concise interpretation they can recognize, correct, or refine.

## Turn boundary

Invoking this skill makes interpretation the entire task for this turn, even when the request describes work to carry out. Return the interpretation and any necessary clarification as the final response, then end the turn. Do not treat the interpretation as a progress update followed by solution design, implementation, or tool calls that begin the underlying work.

Wait for a later user instruction to plan or execute. A correction or confirmation such as "yes, that's what I mean" updates or confirms the understanding; it does not by itself authorize execution.

## Understand and restate

Use the conversation, including earlier corrections and agreements, to understand the desired outcome, the problem behind it, and why it matters to the user. Distinguish the outcome from a proposed mechanism without dismissing explicit constraints.

A request can be complete and clear on the surface and still name only a symptom or a proposed fix, such as "shorter", "more detailed", or "add a dashboard". Say what the user is trying to achieve beneath it, and connect their situation to what the result must do for them. A restatement that someone could carry out literally and still miss the point has not interpreted the request.

Express that understanding in your own words. Organize scattered points, connect reasons to desired outcomes, and describe what the user wants to change. Preserve meaningful distinctions; replacing words with synonyms is not enough.

Treat inferred motives or requirements as tentative. Do not invent features, targets, constraints, or technical decisions to make the request sound complete. When the user has not explained why, leave that motive open rather than supplying one as fact. When the request asks you to evaluate or review something, interpret what the user wants judged and why; do not include the judgment itself.

Restate what is already understandable before asking for more. Ask only when an unresolved ambiguity would materially change the core meaning and context cannot settle it. Focus on the consequential gap; do not turn interpretation into a questionnaire or ask the user to choose a technical solution.

Match the response length to the complexity of the request, preserving the details needed to understand it. On correction, revise the affected understanding without repeating everything or asking for confirmation again.

## Language

Follow Grice's cooperative principle and its four conversational maxims: provide sufficient information without redundancy, make truthful and well-supported claims, keep the response relevant to the question, and express it clearly and in an orderly way. Improve communication efficiency without sacrificing accuracy or necessary depth.

Address the user's current question directly, then give the reasons, conditions, and details needed to understand or judge the answer. Do not expand into every related topic or repeat an already clear point in a closing summary.

Use natural, familiar words to say who does what and what changes. Avoid corporate jargon, invented terminology, decorative metaphors, and inflated phrasing. Keep necessary technical terms and explain them when the reader needs it. Use consistent names for the same things.

Keep wording that is already accurate and clear. Do not replace words or add rhetoric merely to sound professional, vivid, or friendly. Cut repetition and irrelevant material while preserving meaning, important conditions, and uncertainty. Let comprehension guide sentence length and formatting, without fixed word limits or forced lists.

## Example

User: "I'm new to backend work. An agent added caching to my API and it works, but I can't tell whether the design is any good or what I'd need to change if traffic grows. Can you make the agent explain its designs in more detail?"

A literal restatement, "You want the agent to explain its designs in more detail," is accurate but shallow. An agent could follow it by writing longer explanations that leave the user just as unable to judge the design.

Interpretation: "More detail is your proposed fix. The problem is that you can't judge the design or tell when it would stop working, because the explanation doesn't show what the choice depends on. You want explanations you can check and act on: what the design assumes, what it gives up, and what change in your situation would make it the wrong choice. A longer explanation without those would leave you where you are now.

I'm inferring that you also want to build your own judgment over time, not only get an answer about this cache. You said you can't tell, not that you want to learn, so correct me if a one-off review of this design is what you need. This is my reading of what you want from the explanations, not an assessment of the caching design itself."

The interpretation separates the proposed fix from the problem, connects the user's situation to what the explanation must contain, marks the inferred motive as tentative, and does not evaluate the cache. The turn ends here.
