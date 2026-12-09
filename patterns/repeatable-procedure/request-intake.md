---
pattern_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5
pattern_slug: request-intake
title: "Taking In a Request"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# Taking In a Request

## Applies To

The steps a session of this engine carries out on every request that leads to a use case, whichever way it arrives: routed by a steward, brought directly by a member, or a use case a person supplies. The session carries them out; the member whose request it is answers the questions and confirms the result. How to choose which questions reach the member and what each proposes, and why nothing is invented: `guideline:intake`. Why: `decision:2026-11-27-product-takes-in-a-members-intent`.

## Shape

### A Request for a Use Case

1. **Record the request as received.** A routed request keeps a reference to the request it came from; a direct request is recorded as the member stated it.
2. **Restate it as intent**, in the member's terms: who wants to be able to do what, and why, drawn out with `pattern:use-case-intent-questions`. Clarifying is done in place; it is not a result.
3. **Answer each question from the product's records**, and ask the member only what none answers, each question with a proposal where the records support one (`guideline:intake` § Answering From the Records).
4. **Turn every point the member has not settled into a question**, never an assumption (`guideline:intake` § No Requirement Is Invented). A question that blocks confirmation goes in the use case's Open Questions; one that changes nothing in it goes to the backlog (the `use-case` definition § Open Questions, at the version `guideline:use-cases` § The Definition It Conforms To pins).
5. **Write the use case** to that definition, and check it per `guideline:use-cases` § The Checks.
6. **Put it to the member for confirmation** once the battery passes. It is in force only once confirmed; the default confirming role is `product-manager` (`backlog:use-case-confirming-role`).

### A Supplied Use Case

1. **Record its origin:** that a person supplied it, and which member, by the `use-case` definition's `supplied_by_member_uuid`, never by name or contact detail.
2. **Take it as having passed the definition's checks**, which its supplier runs; do not run them again (why: `guideline:intake` § A Supplied Use Case).
3. **Do not rewrite it silently.**

## Example

A member asks directly for borrowers to renew loans online.

1. The request is recorded as the member stated it.
2. Restated: "A signed-in borrower wants to renew a loan online before it is due, so they keep the item longer without visiting a desk."
3. The product's use cases in force already say borrowers sign in to the catalogue, so that is not asked. Whether Renew all is wanted is asked, with the proposal "Yes, beside Renew on each loan", reasoned from the request's wording.
4. The member has not said what happens when the loan records cannot be reached: that blocks confirmation, so it becomes `Q-1` in Open Questions until the member answers.
5. The use case is written and the battery runs.
6. Once it passes, the use case is put to the member, and is in force when confirmed.

## Conformance Question

> A use case written from a request: does it cite the recorded request among its Sources? A supplied use case: does it record its origin by `supplied_by_member_uuid`?
