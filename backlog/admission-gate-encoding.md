---
backlog_item_uuid: c6b2f0ac-2f84-4a99-821d-06cb0751c303
backlog_item_slug: admission-gate-encoding
title: "How an admission gate outcome is recorded and binds"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Writing the engine's first standards, 2026-11-27"
trigger: "A request whose first question is whether the feature belongs in the product, or the scope domain's first standard"
concerns: [decision-records]
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# How an admission gate outcome is recorded and binds

## What

How an admission outcome (admitted, declined, deferred with what reopens it) is recorded and binds. A proposal exists; it is not ruled and is not encoded in these first standards.

## Why It Matters

Until it is settled, admission is the member's own statement noted on the use case (`decision:2026-11-27-product-takes-in-a-members-intent`), and a repeated request cannot be answered by lookup.

## Context to Resume

- Direction, 2026-11-16: the engine evaluates every feature request against its standards; with sign-off required it recommends with its rationale, otherwise it approves or denies; its call can always be contested and escalated to a person.
- Proposal (not ruled): a gate outcome is a Change to one feature register entry, naming the admission criteria and how they were applied; it binds by sign-off under the reviewer's `review` setting, or on standing authority under `notify` or `silent` when two independent agents would reach the same outcome; it is a Decision only when it settles how later requests are judged; every evaluated request keeps an entry; disagreement is an objection and the outcome stays in force meanwhile; upheld objections measure the gate.
- Exposure of a built feature (staged rollout, plan inclusion, experiment cohort) is outside this engine's bounds in the proposal.
- Open within the proposal: the feature entry's fields and where rank is kept; whether admission criteria are standards (and so need sign-off to change).
- Settled 2026-11-27: to be defined later.
- The kernel's Change and objection kinds are being built before the first merge; their fields are not yet decided.

## Intended Shape

A Decision for the scope domain, written once the kernel's Change and objection fields exist and the proposal is ruled on.
