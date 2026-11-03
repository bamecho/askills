# Design Decisions Checklist

Use this checklist before writing the design doc. Answer every question that applies to your change. Skip questions that are not relevant (mark as "N/A" with reason).

## Core Decisions

| Decision | Question | Answer Required |
|----------|----------|-----------------|
| **Behavior** | What behavior does this implement? Which spec, requirement, or user story describes it? | Cite spec/requirement or write 2-3 line description |
| **Owner** | Which single module/component owns the mutable state? Who accepts writes? | Name the owner. Only one owner per state. |
| **Contract** | What is the smallest public interface? What types, methods, or events are exposed? | List key function signatures or event types |
| **Reuse** | Which existing code already does part of this? Why create a new path vs reusing existing? | Cite existing code or explain why new |
| **Layer** | Which layer/module owns new code? What can it depend on? | Name layer and allowed dependencies |

## State and Data Flow

| Decision | Question | Answer Required |
|----------|----------|-----------------|
| **Data structures** | What are the key data structures? Who owns them? | Describe main types and ownership |
| **Data flow** | How does data enter, transform, and leave? What is the complete path? | Input → Processing → Output path |
| **State mutation** | Where is state mutated? Is it justified? Could it be stateless? | Identify mutation points and justify |
| **Persistence** | What persists? Where? Who reads it? | Storage mechanism and read paths |

## Time and Events

| Decision | Question | Answer Required |
|----------|----------|-----------------|
| **Async behavior** | Is this synchronous or asynchronous? Why? | Sync/async and reason |
| **Event ordering** | What is the event sequence? Can events arrive out of order? | Describe ordering constraints |
| **Idempotency** | Can operations be retried safely? What makes requests unique? | Yes/No and deduplication key if needed |
| **Error handling** | What can fail? How are errors propagated? Can operations be rolled back? | List failure modes and recovery |

## Boundaries and Integration

| Decision | Question | Answer Required |
|----------|----------|-----------------|
| **Module boundaries** | Where are boundaries placed? Why there vs elsewhere? | Name boundaries and reasoning |
| **Interface depth** | Does the interface hide complexity? Is it too thin or too thick? | Assess interface quality |
| **Adapters** | Are adapters needed at boundaries? Where? | Placement and purpose |
| **Dependencies** | What does this depend on? Are dependencies justified? | List dependencies and reasons |
| **Callers** | Who will call this? Cite 2-3 real call sites. | Cite actual usage sites |

## Quality Checks

| Check | Question | Status |
|-------|----------|--------|
| **Single responsibility** | Does each module do one thing? | ✓ / ✗ / needs review |
| **Minimal interface** | Is the public surface as small as possible? | ✓ / ✗ / needs review |
| **No shared coordination** | Does ownership avoid split brains and coordination protocols? | ✓ / ✗ / needs review |
| **Design data first** | Are data structures designed before operations? | ✓ / ✗ / needs review |
| **Simplest that works** | Is complexity justified by proven need? | ✓ / ✗ / needs review |

## Patterns to Reject

Reject these anti-patterns during design:

- **Split ownership**: Two modules both claiming to own the same state
- **Pass-through layers**: Forwarding without adding value or policy
- **Premature abstraction**: Adapter for one implementation "in case we need more"
- **Shared mutable state**: Multiple writers coordinating through shared memory
- **Deep imports**: Reaching into internal implementation instead of using contract
- **God module**: One module doing unrelated responsibilities
- **Data structure mismatch**: Different representations crossing boundary without translation

## Notes

- Answer "N/A" with reason for irrelevant questions
- Cite real code paths with `path:line` format
- Update answers if design changes during synthesis
- Keep this checklist with the design doc for traceability
