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

How a request becomes a use case's intent, whether a steward routes it here, a member brings it directly, or a person supplies a use case. Read it before acting on any request. Why: `decision:2026-11-27-product-takes-in-a-members-intent`.

## One Intake, Whichever Way the Request Arrives

1. **The request is recorded as received.** A routed ask keeps a reference to the request it came from; a direct request is recorded as the member stated it.
2. **The request is restated as intent:** who wants to be able to do what, and why, in the member's terms. Clarifying is done in place; it is not a result.
3. **Self-check, then ask.** Every question is first answered from the product's own records (its use cases in force and, once they exist, its product definition and feature register). The member is asked only what no record answers, and each question offers a proposal where one can be reasoned from the records.
4. **No requirement is invented.** A gap the member has not settled becomes a question; it is never filled with an assumption. Which questions a use case carries, and where one that changes nothing in it goes, is the `use-case` definition's (`standard-modules/result-kind/use-case/definition.md` § Open Questions in `convergence-engine-standards`). The product's posture (`registry:postures`, `guideline:postures`) guides the proposals offered with a question.
5. **The use case is written and checked** per `guideline:use-cases`, then put to the member for confirmation. It is in force only once confirmed; the default confirming role is `product-manager` (`backlog/use-case-confirming-role.md`).

## A Supplied Use Case

A use case a person supplies is taken in as a supplied result:

- its origin records that a person supplied it and which member, by reference, never by name or contact detail (the `use-case` definition's `supplied_by_member_uuid`);
- it is taken as having passed the `use-case` definition's checks, which its supplier runs, and this engine does not run them again (the module's Decision "The definition owns every check that runs on the file; the producer keeps what only it can judge", in `convergence-engine-standards`);
- the engine does not silently rewrite a supplied use case.

## Admission, Until the Scope Domain Has Standards

Whether the feature belongs in the product is the member's own statement, noted on the use case. How an admission gate binds is open: `backlog/admission-gate-encoding.md`.
