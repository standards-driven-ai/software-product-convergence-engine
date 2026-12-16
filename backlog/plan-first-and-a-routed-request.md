---
backlog_item_uuid: 678bff1d-ee79-402e-8724-de6baffb9793
backlog_item_slug: plan-first-and-a-routed-request
title: "Agreeing the plan first when a request is routed with no maintainer in the session"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A use-case session routed by a steward, 2026-12-09"
trigger: "Before the next request a steward routes to this engine"
concerns: [session-conduct]
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# Agreeing the plan first when a request is routed with no maintainer in the session

## What

This engine's `CLAUDE.md` says: "Plan first. Agree the plan with the maintainer before editing." A request a steward routes here reaches a session that has no maintainer in it: the steward is the party the session answers to. Taken literally, the rule stops every routed request; the first routed session proceeded on the ask instead.

## Why It Matters

A rule that is set aside whenever it is inconvenient stops being followed when it matters. Either the plan is agreed with someone for a routed request, or the rule says it does not apply and what replaces it.

## Context to Resume

- `decision:2026-11-27-product-takes-in-a-members-intent` takes intent in through a steward or directly, and `pattern:request-intake` covers every way a request arrives (routed, direct, supplied); neither addresses agreeing a plan.
- The same line is in the kernel's engine scaffold template (`templates/engine-repository/CLAUDE.md.tmpl` at the kernel commit this engine pins), from which each engine's `CLAUDE.md` is generated; on 2026-12-15 it was also found in the kernel's own `CLAUDE.md` and in Software Design's and Software Implementation's. The scaffold is the kernel's (`guideline:repository-routing` in the kernel), so the fix is made there once and migrated into each engine; this item holds the gap for this engine until it is.
- The kernel's `guideline:session-conduct` § Acting on Intent says that in a chain, intent travels with the request; option 1 below follows it.
- Options:
  1. A routed request carries its plan, agreed at the steward, and the session states any departure from it back to the steward.
  2. The session agrees its plan with the steward, which puts to the maintainer only what the request's rulings leave open.
  3. The rule applies only to work the maintainer brings directly; a routed session follows the request and its intake procedure.
- **Defined target:** the working agreement says who the plan is agreed with for each way a request arrives (direct, routed by a steward, supplied), and what a routed session does when its plan departs from the ask.
- **Known gap meanwhile:** the agreement as written cannot be met inside a routed session, and the first routed session proceeded on the ask without a waiver. Until it is ruled, the agreement stands: a routed session puts its plan to the maintainer through the steward before editing, unless the maintainer waives that for the request.

## Intended Shape

A revised "Plan first" agreement in the kernel's scaffold template, migrated into this engine's `CLAUDE.md`, or this engine's own wording if the kernel's owners decline.
