# Design Completion Review

Use this review after walking the scenarios. Check the applicable concerns; omit irrelevant topics from the document rather than copying this whole checklist into it.

## Coverage and grounding

- Every established behavior in scope maps to a responsible module, contract or operation, and outcome. Preserved behavior has a named compatibility constraint where relevant.
- Existing facts have code or document evidence. Proposed paths and examples are clearly marked. A new project does not require fictional existing callers.
- Each module has a responsibility and code location. Dependencies respect the repository's rules. Existing capabilities are reused or there is a concrete reason to replace them.
- Shared edit points account for callers with different meanings or effects. Preserved and isolated behavior is identified, and limits of reference searches are visible where they affect compatibility confidence.

## Data and contracts

- The important data shapes, identities, relationships, and legal states are defined. Signature types are explained or linked to existing definitions.
- Authoritative data, drafts, and derived values are distinguished. Representation conversions and invalid combinations have a named validation or enforcement point.
- Each boundary describes inputs, results, applicable preconditions, effects, and failures. Callers can tell what a successful return guarantees.
- A representative caller can use each new or changed public interface without reconstructing hidden coordination; necessary caller-specific policy remains explicit.
- Each mutable fact has a named authority for accepting changes. Storage and derived views have explicit relationships to that authority.

## Execution and correctness

- Representative normal and exceptional scenarios can be walked through the same modules and contracts without inventing another component or architectural decision.
- Relevant time rules are resolved: event order, concurrent updates, duplicate requests, stale results, cancellation, retry boundaries, and recovery. State which operation enforces each applicable rule.
- Relevant external constraints such as authorization, latency, capacity, and resource lifecycle have a structural response. Use agreed constraints; do not invent targets or add infrastructure without evidence.
- Invariants have an enforcement point and an observable check. State what a later test would observe; designing checks does not require writing or running tests here.
- Names, ownership, dependency arrows, signatures, and flows agree. Distinguish current and proposed structure throughout.

## Adequacy and scope

- Each new boundary or abstraction solves a current responsibility, representation, policy, or integration problem. Small changes do not acquire unnecessary layers.
- The grouping and owner choices follow from concrete rules, fact sources, or dependencies. Type names and pattern names alone do not explain the design. Each added state field or coordination mechanism has a current purpose.
- A reader can follow an established behavior through the code design and understand the consequential choices in plain language.
- Product choices are treated as inputs. Open product questions are visible rather than silently answered by the architecture.
- No unresolved question could change ownership, public behavior, data integrity, a boundary, or compatibility while the document claims to be ready.

## Completion decision

**Ready for implementation:** All applicable checks pass. Remaining choices concern private implementation, such as helper extraction or a local algorithm that preserves the stated constraints.

**Provisional:** A consequential decision remains unresolved. Name the decision, the affected design parts, and the information needed to resolve it. Independent portions may be complete, but do not present the whole design as ready.

Readiness is a judgment about the design, not evidence that the future implementation works.
