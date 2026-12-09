---
backlog_item_uuid: 30a48de4-d788-497f-b7cd-d7914fad21bd
backlog_item_slug: confirmed-intent-generalization
title: "Whether every action rests on a confirmed intent or a standard in force"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Writing the engine's first standards, 2026-11-27"
trigger: "The kernel's request record is designed"
concerns: [session-conduct]
related_records:
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
---

# Whether every action rests on a confirmed intent or a standard in force

## What

Whether "build only on a confirmed use case or a standard in force" generalizes to every action. Proposed, not ruled: an action that adds or changes what the work does rests on a confirmed intent; upkeep rests on a standard in force; if neither applies, the agent raises the need and does not act. Each engine would name its own form of confirmed intent.

Settled 2026-11-27: acting on intent is foundational to every engine, not only Software Product, and an intent may be settled before an engine is called in a chain. A kernel-level request record is planned to hold the request, its intents, the intake attestations and the check-completion attestations. Open: that record's shape, and whether upkeep resting on a standard in force generalizes too.

## Why It Matters

If ruled, this engine's use case becomes the software form of a kernel principle, and the upkeep line in `decision:2026-11-27-what-product-produces-and-its-bounds` cites the kernel instead of restating a ruling shared by several engines.

## Context to Resume

- The software rule was ruled 2026-11-24 and binds every engine that builds software; its proposed shared home is the standards repository, or the kernel if it generalizes.
- The terms "confirmed intent" and "standard in force" were to go through a naming pass.

## Intended Shape

On a ruling, the bounds Decision is revised to cite the principle at the pinned kernel or a selected standard, and names `use-case` as this engine's form of confirmed intent.
