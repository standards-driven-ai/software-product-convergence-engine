---
guideline_uuid: 440254f9-0e84-4c07-8717-fe81f6223424
guideline_slug: intake
title: "Taking In a Member's Intent"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# Taking In a Member's Intent

How a request becomes a use case's intent, whether a steward routes it here, a member brings it directly, or a person supplies a use case: which questions reach the member, what they propose, and why nothing is filled by assumption. Read it before acting on any request. Every request is taken in by the same steps, `pattern:request-intake` (a steward adds coordination, never a different standard); the questions that draw out the intent are `pattern:use-case-intent-questions`. Why: `decision:2026-11-27-product-takes-in-a-members-intent`; the split into patterns, `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.

## Answering From the Records

1. **Every question is first answered from the product's own records:** its use cases in force and, once they exist, its product definition and feature register. The member is asked only what no record answers.
2. **A question offers a proposal wherever one can be reasoned from the records**, for the member to accept or correct. The product's posture (`registry:postures`, `guideline:postures`) guides the proposals offered.

## No Requirement Is Invented

A gap the member has not settled becomes a question; it is never filled with an assumption. Which questions a use case carries, and where one that changes nothing in it goes, is the `use-case` definition's § Open Questions, at the version `guideline:use-cases` § The Definition It Conforms To pins.

## A Supplied Use Case

A use case a person supplies is a supplied result, taken in by `pattern:request-intake` § A Supplied Use Case. Its checks are its supplier's because the `use-case` module rules that the definition owns every check that runs on the file and the producer runs them once (the module's Decision "The definition owns every check that runs on the file; the producer keeps what only it can judge", in `convergence-engine-standards`).

## Admission, Until the Scope Domain Has Standards

Whether the feature belongs in the product is the member's own statement, noted on the use case. How an admission gate binds is open: `backlog/admission-gate-encoding.md`.
