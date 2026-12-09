---
guideline_uuid: 0cafe681-26be-436b-8008-6dda37d766b4
guideline_slug: use-cases
title: "Writing and Checking a Use Case"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
---

# Writing and Checking a Use Case

How precise a use case this engine writes or takes in must be, the definition it conforms to, and the checks it passes before a member confirms it. Read it before writing, revising or checking a use case. Why: `decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour`.

## The Standard

A use case this engine writes, or takes in from a person, is precise enough that independent readers given only the use case, and the standards they would build under, derive the same behaviour: the same flows, the same acceptance criteria, and the same order wherever order carries behaviour. How the use case maps to the design is the design's to say, through the responsibilities it defines.

## The Definition It Conforms To

Every use case conforms to the `use-case` definition, version 0.1.0, cited by path and version until this engine selects and pins the released module (`backlog/pin-the-use-case-definition.md`). The definition owns, and this engine does not restate:

| What a use case holds | The definition's section | Its checks |
| --- | --- | --- |
| The parts, in order, none left blank | § Parts | `USE_CASE_PARTS`, `USE_CASE_IDENTIFIERS` |
| Alternative and error flows that name where they branch and where they rejoin or end | § Flows | `USE_CASE_FLOW_LINKS` |
| Acceptance criteria, each one observable outcome, with a positive and a negative test, covering every flow | § Criteria | `USE_CASE_CRITERION_FORM`, `USE_CASE_FLOW_COVERAGE`, `USE_CASE_ONE_BEHAVIOUR`, `USE_CASE_NEGATIVE_TEST` |
| Quality criteria stated with a measure, threshold or check | § Criteria | `USE_CASE_MEASURABLE_QUALITY` |
| Constraints a member imposes on how something is built, each with its reason, never written as a flow step or criterion | § Constraints | `USE_CASE_CONSTRAINTS`, `USE_CASE_OBSERVABLE` |
| Deferred scope with its target, what reopens it and the gap meanwhile | § Deferrals | `USE_CASE_DEFERRALS` |
| Every statement traced to a request, a supplied result or a ruling | § Sources | `USE_CASE_SOURCES`, `USE_CASE_SOURCE_SUPPORTS` |
| Only open questions that block confirmation, each naming what it affects; one that changes nothing goes to the backlog | § Open Questions | `USE_CASE_OPEN_QUESTIONS` |
| What the actor or an outside system can observe, never how it is built | § What It Is Not | `USE_CASE_OBSERVABLE`, `USE_CASE_ONE_GOAL` |
| Versions, and criteria never renumbered | § Versions of a Use Case | `USE_CASE_VERSIONS` |

## What This Engine Adds

1. **Order stated, not implied.** Wherever the order of steps changes the outcome, the flows and the acceptance criteria state the order.
2. **Nothing filled by assumption.** A statement with no source in the member's request, a supplied result or a ruling becomes an open question, per `guideline:intake` § One Intake, Whichever Way the Request Arrives, step 4.

## The Checks

The full guardrail battery runs on every result this engine produces, each applicable guardrail in it, the definition's checks included (definition § Checks). It runs once this engine completes its portion of a request and before this engine's branch merges to the request branch (the request branch is what merges to main). A result is fully settled and checked before it passes to another engine or is committed. The one check this engine adds:

- **Reproducibility**, a model-run check: two independent readers, each given only the use case, restate its flows, criteria and order. Every difference between the two restatements is a defect in the use case, traced to the passage that allowed it and fixed there, never resolved by picking one reader's version. The readers follow the kernel's explain-back guardrail: `backlog/reproducibility-check-method.md`.

A use case is put to the member for confirmation only after the battery passes.
