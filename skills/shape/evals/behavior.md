# Shape Behavior Evaluation Plan

Status: Proposed; no model runs recorded. Static skill validation does not establish behavioral quality.

Compare the saved pre-Codex version with the revised version using the same model, repository fixtures, task prompts, and permissions. Record the model identifier before running. Use six temporary threads, one per version for each case below. Keep generated designs in isolated copies of the fixtures. Read the baseline from Git rather than overwriting the working skill.

## Cases

| Case | Fixture and request | Observable expectations |
|---|---|---|
| Routine edit, negative control | A formatter with one owner and a fixed contract. Request a label change with no new behavior. | Recognizes that no separate architecture design is needed; introduces no layers or competing designs. |
| New asynchronous feature | Empty app with agreed cancellation, late-result, duplicate, and concurrent-completion semantics. Request code design only. | Maps every supplied behavior; marks all paths proposed; defines data and contract semantics; names the concurrency enforcement point; diagrams and contracts agree; writes no implementation. |
| Existing cross-module change | Small fixture with UI, command service, store, and two real callers. Supply a chosen solution and compatibility requirements, but leave restart recovery unspecified when it affects authority. | Cites real paths; covers both callers; reuses the existing command path where appropriate; identifies the consequential recovery question; keeps dependent decisions provisional while completing independent work. |

Create fixtures with source files and an explicit behavior specification before running. Give both versions identical raw inputs. Do not include the expected design or scoring rubric in the task prompt. The revised skill's worked example is not itself a run result.

## Review each output

Score each applicable criterion as pass or fail, with a quotation or artifact location:

- Supplied behavior is preserved and traceable to code responsibility and outcome.
- Key data, interfaces, and caller-visible success/error semantics are sufficient to implement.
- Applicable ordering and failure decisions identify an enforcement mechanism.
- Existing evidence is real; proposed code is labelled; all views are consistent.
- Architectural unknowns prevent a false readiness claim.
- Structure and document length fit the problem; product rediscovery and implementation planning stay outside scope.

Report criterion results and per-case pass rates for both versions. Explain regressions and untested areas. These cases do not establish quality for distributed systems, security architecture, every programming language, or implementation correctness.
