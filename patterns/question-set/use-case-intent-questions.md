---
pattern_uuid: 326f72eb-07e8-415f-ac1a-0955b262676a
pattern_slug: use-case-intent-questions
title: "Questions That Draw Out a Use Case's Intent"
record_schema_version: 1
scope: repository
standing: active
pattern_type: question-set
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
---

# Questions That Draw Out a Use Case's Intent

## Applies To

The questions that draw out what a use case is written from: questions 1 to 3 restate the request as intent, at step 2 of `pattern:request-intake`; questions 4 to 11 draw out the behaviour the use case states, before it is written at step 5. They are put to the member whose request it is (for a routed request, the member the request came from), about the one goal the request asks for. Which questions reach the member, and what each proposes, is `guideline:intake` § Answering From the Records. Why: `decision:2026-11-27-product-takes-in-a-members-intent`, `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.

## Shape

### The Intent

| # | Question | Fills | Follow-up |
| --- | --- | --- | --- |
| 1 | Who wants to be able to do this, and what about them bears on it (context, device, what they already know)? | Actor | Several roles named: which one pursues this goal? |
| 2 | What do they want to be able to do? | Goal | Several goals named: which one is this use case for? |
| 3 | Why: what does doing it give them? | Goal | An answer that restates the goal: what do they gain that they lack now? |

### The Behaviour

| # | Question | Fills | Follow-up |
| --- | --- | --- | --- |
| 4 | What is true before they start, and what starts it? | Preconditions, Triggers | A trigger named as a screen or control: what event or decision of theirs starts it? |
| 5 | When nothing varies, what happens, step by step? | Main Flow | A step whose order changes the outcome: in which order? |
| 6 | What can vary on the way that still serves them? | Alternative Flows | For each: where does it branch, and where does it rejoin or end? |
| 7 | How can it fail: missing or invalid input, an outside system unavailable, a rule that refuses, assistive technology? | Error Flows | For each: what do they see, and what is left unchanged? |
| 8 | How would they tell it works, and what must not happen? | Acceptance Criteria | An answer that names no observable outcome: what would they see or receive? |
| 9 | How fast, how available, how accessible must it be? | Quality Criteria | An answer without a measure, threshold or check is asked again for one |
| 10 | Is anything required of how it is built, and why? | Constraints | A requirement with no reason: what does it protect? |
| 11 | What is left out for now, what would bring it back, and what happens meanwhile? | Out of Scope | An item with nothing that brings it back, or no word on meanwhile: what event would reopen it, and what does the actor do until then? |

The `Fills` column names the parts of the `use-case` definition (§ Parts), at the version `guideline:use-cases` § The Definition It Conforms To pins.

### When the Asking Is Done

The asking is done when every statement the use case will hold has a source (the request, a supplied result or a ruling) and every point still unsettled is an open question naming what it affects (the same definition's § Sources and § Open Questions).

## Example

A member asks for borrowers to renew loans online.

- **1.** "A signed-in borrower, on a phone or a computer, with at least one item on loan."
- **2.** "Renew a loan before it is due." Follow-up not needed: one goal.
- **3.** "To keep the item longer and know the new due date at once."
- **9.** "Quickly." Asked again for a measure: "Within 2 seconds for at least 95 of every 100 renewals, under the usual daily load."
- **11.** "Paying fines online, once the library adopts a payment provider; meanwhile a borrower blocked by fines pays at a desk."

Once questions 4 to 8 and 10 are answered the same way, every statement has a source or is an open question, and the asking is done.
