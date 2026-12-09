---
decision_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9
decision_slug: 2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour
title: "A use case is precise enough that independent readers derive the same behaviour"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [documentation, guardrails]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# A use case is precise enough that independent readers derive the same behaviour

## Challenge Statement

A convergence engine exists so that independent sessions given the same request reach the same result. What is built from a use case can converge only as far as the use case allows: wherever it is silent or ambiguous, two readers take it differently, and both are right. Three engineering principles bear on what a use case must say for the work built from it to follow them: execution order that carries behaviour is stated in the feature's description and acceptance criteria rather than implied by structure; every rule implies a negative test; and deferred scope records its defined target, the trigger that reopens it, and the known gap meanwhile. A use case does not determine how code is organized: it maps to the design through responsibilities, which the design defines, and responsibilities anchor the same function inventory and call graph; with per-language realizations they let one language be swapped for another. This engine's use case carries acceptance criteria and quality requirements (`decision:2026-11-27-what-product-produces-and-its-bounds`).

What a use case is, its parts and the checks anyone holding one can run, belong to the shared `use-case` definition, so that a person who supplies a use case can check it without this engine. That definition is drafted in full as version 0.1.0 (`standard-modules/result-kind/use-case/definition.md` in `convergence-engine-standards`, a draft). It builds on the use-case format published on the project's website and adds two things that format lacks: each out-of-scope item records what reopens it and the gap meanwhile, and every statement traces to its source. Constraints a member imposes on how something is built have a part of their own. What remains for this engine is how precise its own use cases must be beyond the definition, and how anyone would know.

## Decision

A use case this engine writes or takes in is precise enough that independent readers given only it, and the standards they would build under, derive the same behaviour. It conforms to the shared `use-case` definition, version 0.1.0, which owns the parts and checks; this engine adds that order is stated wherever it carries behaviour and that nothing is filled by assumption, and it adds one model-run check, reproducibility by two independent readers, run with the full battery before the member confirms the use case. The standard, the definition's parts and checks, and when the battery runs: `guideline:use-cases`.

## Rationale

Reproducible behaviour is the property the consumer needs from a use case, so the standard names it directly rather than a proxy such as length or template completeness. Everything else in this Decision serves that property, and the options differ in where each check lives and what it can see.

The definition's parts and checks turn the engineering principles into what a use case must say for them to be followable downstream: negative tests need criteria for what must not happen, and deferred scope needs its trigger and gap. Homing every check a holder can run on the file in the definition gives each check one home and holds a supplied use case to exactly the checks this engine's own use cases meet. Keeping a second completeness check here would let this engine's standards read whole without opening the definition, but two homes for one check drift apart, and a supplier would have to run this engine's copy too.

What stays here is what only the producer can judge: whether independent readers derive the same behaviour, whether order that changes the outcome is stated, and how a gap becomes a question rather than a guess. A template-completeness check alone would be cheap and wholly rule-based, but a use case can fill every section and still leave two readers free to diverge. Building the design twice would measure the outcome itself, but it costs a full design per check and does design work outside this engine's bounds. Two blind readings sit between those: they test the property directly at the cost of two readings, and tracing every difference to the passage that allowed it fixes the cause, where choosing a reading would fix only the symptom and leave the next reader free to diverge.

No single check is the evidence. The two-reader check is only part of what covers a use case: the battery runs whole, the definition's checks among it, so this Decision does not rest on one check. Running the battery once the engine's portion is done, and before its branch merges to the request branch, means a result passes to another engine or is committed only when it is settled.

Keeping the use case to the problem, and its mapping to responsibilities on the design side, leaves design choices to the design, where its own standards rule them. An acceptance criterion does not map one to one onto a function: a criterion may bear on functions other criteria also use, and full coverage of behaviour comes through the responsibilities that map the use case to the design.

**When to revisit:** when a later version of the `use-case` definition changes a part or check this Decision cites; when this engine can pin the definition (`backlog/pin-the-use-case-definition.md`); when the reproducibility check's misses or cost are measured; when the design side reports divergence that a use case meeting this standard allowed.

## Options Considered

### Name reproducible behaviour as the standard; cite the definition for every check a holder can run; keep the blind restatement here (chosen)

**Advantages**

- Tests the property the consumer depends on, not a proxy for it.
- Each check has one home; a supplier runs the same checks without this engine.
- Each difference between readers points at a passage to fix, so the cause is fixed rather than one reading chosen.
- The two-reader check is one part of a full battery, so the standard does not hinge on any single check.

**Disadvantages**

- Two extra readings per use case, at a cost not yet measured.
- Until the definition can be pinned, a change to it reaches this engine unannounced.

### Keep a completeness check here beside the definition's

**Advantages**

- This engine's standards read whole without opening the definition.

**Disadvantages**

- Two homes for one check, which drift apart.
- A supplier would have to run this engine's copy too, so a use case checked against the definition alone could still fail here.

### A template-completeness check only

**Advantages**

- Cheap, and every check rule-based.

**Disadvantages**

- A use case can fill every section and still leave two readers free to diverge.
- Measures a proxy, so a passing use case says nothing about whether the design built from it will converge.

### Judge precision by building the design twice

**Advantages**

- Measures the outcome itself.

**Disadvantages**

- Costs a full design per check.
- Does design work this engine's bounds exclude.

## Consequences

- Every use case conforms to the `use-case` definition 0.1.0 and passes the full battery, the definition's checks and two blind readings among it, before confirmation.
- The definition's rule-based checks run as its tool, `use-case-check` (`standard-modules/result-kind/use-case/checks/` in `convergence-engine-standards`); agents do not run them by hand.
- What is built has positive and negative tests for each acceptance criterion; a criterion may bear on functions that other criteria also use.
- A deferral is never lost: its target and trigger travel with the use case.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
