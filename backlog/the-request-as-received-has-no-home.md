---
backlog_item_uuid: f6cad70d-424c-40ee-ad83-8e0c7af9998f
backlog_item_slug: the-request-as-received-has-no-home
title: "Where a request is recorded as received"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A use-case session routed by a steward, 2026-12-09"
trigger: "The kernel's request record is built, or a second routed request reaches this engine"
concerns: [repository-structure, sourcing]
related_records:
  - {record_kind: pattern, record_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5, record_title: "Taking In a Request"}
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# Where a request is recorded as received

## What

Step 1 of `pattern:request-intake` says to record the request as received, and that a routed request keeps a reference to the request it came from. Neither names a home or a record kind for it. A routed request reaches this engine's session as a message; nothing stores it where the session, or the use-case source check that cites it, can read it.

## Why It Matters

The `use-case` definition, version 0.1.0 (`guideline:use-cases` § The Definition It Conforms To), requires every statement to cite a source, and a request is the first source a use case cites. With no home, a session either invents one, which is what happened on the first routed request, or cites the request in a form no check can resolve. Two sessions given the same request then record it in different places.

## Context to Resume

- **Partly covered by the kernel's `backlog:request-record`** (in `convergence-engine-kernel`): a kernel record kind for a request, its restated intents and its attestations, whose trigger includes the steward's intake being built. That item gives the request a kind; it does not say where a request routed into a workspace's product is kept, or how this engine's procedure cites it.
- **Defined target:** once the request record exists, step 1 of `pattern:request-intake` names it: a routed request is cited by its request UUID, at the home the kernel's request record sets, and the steward's log of the ask is readable by the session that takes it in; a direct request is written as a request record at the same home. The `use-case` definition's locator for a `request` source (version 0.1.0, owned by the `use-case` module in `convergence-engine-standards`) then names that form, in place of its interim `the member's statement of {YYYY-MM-DD}`. Until then, the kernel's `pattern:citation-form` § A member's statement already requires a statement held only in a conversation to be recorded before it is cited; this item gives that record a home.
- **If the kernel's request record is not built first:** this engine rules an interim home under the product's own directory, and its form, in a new Decision that revises `decision:2026-11-27-product-takes-in-a-members-intent`, with its line in `pattern:request-intake` step 1, so sessions stop inventing one.
- **Known gap meanwhile:** no home is ruled, so two sessions record the same request in different places. A session that must record the ask to cite it records the home it chose as an Assumption (the kernel's `guideline:assumptions-objections-and-waivers` § Assumptions, gap kind `missing-standard`) and names it in its pull request.
- `decision:2026-11-27-product-takes-in-a-members-intent` § When to revisit already names the request record's arrival.

## Intended Shape

`pattern:request-intake` step 1 names the request record's home and citation form; the use-case definition's `request` locator follows it.
