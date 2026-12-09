---
decision_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09
decision_slug: 2026-11-27-product-takes-in-a-members-intent
title: "Software Product takes in a member's intent, through a steward or directly"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [session-conduct]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Software Product takes in a member's intent, through a steward or directly

## Challenge Statement

A use case is only as good as the request it was written from. Requests reach this engine two ways: a steward routes a member's ask here (engines coordinate only through a steward), or a member works with the engine directly, which every engine must support (the kernel's Decision that engines cite only the kernel and the standards they select). A third path exists too: a person may supply a use case themselves, and a supplied result records who supplied it. Without one intake standard, two sessions given the same request would ask different questions, fill different gaps with guesses, and produce different use cases, which defeats the reproducibility the next step depends on. Every request is evaluated against this engine's standards, and a request found unclear opens a conversation rather than a guess; both start here. Acting on a member's intent is not this engine's alone: it is foundational to every engine, and an intent may be settled before this engine is called in a chain. A kernel request record is planned to hold the request, its intents, the intake attestations and the check-completion attestations. This Decision is Software Product's part of that intake, and will cite the record once it exists.

## Decision

One intake, whichever way a request arrives: it is recorded as received, restated as intent in the member's terms, answered from the product's records before the member is asked, never filled by assumption, then written, checked and put to the member for confirmation. A use case a person supplies is taken in as a supplied result, as checked by its supplier and never silently rewritten. Until the scope domain has standards, admission is the member's own statement. The steps: `pattern:request-intake`; their conditions: `guideline:intake`.

## Rationale

Intake is where a request becomes intent, and intent is where two sessions first converge or diverge. The perspective behind this Decision is that a use case must trace to what a member actually wants, so the intake is built to surface intent faithfully, at the lowest cost to the member, and the same way however the request arrives.

One intake for routed and direct requests keeps a steward optional: the engine behaves the same either way, and a steward adds coordination, not a different standard. Anchoring the restated intent in the member's terms, and answering from records before asking, keeps both the member's time and the result's variance low.

The two rejected options each trade a guarantee for a saving. Filling unsettled requirements with recorded assumptions saves the member a wait, but a guess that reaches the design is built, and nothing downstream can tell it from the member's word; refusing to guess is the difference between a use case and a plausible one. Checking a supplied use case again on receipt would catch a supplier who skipped a check, but checks are the costliest part of the work, and the same thing is not checked twice unless a check has found something. Holding a supplied use case to the definition's checks, run once by whoever supplies it, keeps it as reliable as one written here; declining to rewrite it follows the rule to reject rather than coerce.

A supplied result records who supplied it, so its origin is never lost; recording the member by reference keeps personal details in the workspace.

**When to revisit:** when the kernel's request record is built (this Decision then cites it); when the kernel's supplied-result mechanism is built and fixes the origin field's shape; when the scope domain gets its first standard (admission then follows that standard); if the confirmed-intent principle is ruled and names this engine's form of intent differently; if suppliers are found to skip the definition's checks.

## Options Considered

### One intake for routed, direct and supplied requests (chosen)

Every request is recorded, restated as intent, answered from records before the member is asked, and never filled by assumption. A supplied use case is taken as checked by its supplier.

**Advantages**

- The engine works the same with or without a steward.
- Supplied and written use cases meet the same checks, each run once, by whoever produces the use case.
- Every requirement traces to the member, a record in force, or an open question.
- The member is asked only what no record answers, and each question comes with a proposal where one can be reasoned.

**Disadvantages**

- A supplier who skipped the checks passes on an unchecked use case, and nothing here catches it.
- A request with unsettled gaps waits on the member before a use case can be confirmed.

### Check supplied use cases again on receipt

**Advantages**

- Catches a supplier who skipped a check.

**Disadvantages**

- Runs again the checks the supplier ran; checks are the costliest part of the work, and repeating one that found nothing adds cost without adding assurance.

### Fill unsettled requirements with recorded assumptions

**Advantages**

- A use case can be produced without waiting on the member.

**Disadvantages**

- A guessed requirement is built as if confirmed; nothing downstream distinguishes it from the member's intent.
- Two sessions guess differently, so the same request yields different use cases.

## Consequences

- Every use case traces to a member's statement, a record in force, or an open question; never to the session's own judgement.
- Intake needs the `product-manager` role shipped before a use case can be confirmed by anyone but the maintainer.
- The `use-case` definition records the supplier as `supplied_by_member_uuid`; if the kernel's supplied-result mechanism fixes the origin field otherwise, the definition follows it. This Decision fixes only what must be recorded.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
