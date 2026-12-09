---
backlog_item_uuid: 02336170-c8b8-48dc-a1ef-be360ab8fe6b
backlog_item_slug: share-the-intake-skeleton
title: "Share one intake skeleton between engines"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by_record: {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
trigger: "A second engine writes its intake as a repeatable-procedure pattern"
concerns: [session-conduct]
related_records:
  - {record_kind: pattern, record_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5, record_title: "Taking In a Request"}
---

# Share one intake skeleton between engines

## What

`pattern:request-intake` takes a request in: record it as received, restate it, answer from records before asking, never invent, write, check, confirm. Only the writing and checking are specific to a use case; the rest is how any engine takes in an input.

## Why It Matters

Once a second engine states its intake, two wordings of one skeleton invite two behaviours on the same request.

## Context to Resume

- Found while making this engine's guidelines into patterns: `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.
- An engine cites only the kernel and the standards it selects (`decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`), so a shared skeleton lives in the kernel or in a standard module each engine selects.
- The kernel plans a request record holding a request's intents and intake attestations: `backlog:request-record`.

## Intended Shape

A `repeatable-procedure` for taking in an input, in the kernel or a shared module, with named points where an engine adds its own checks; this engine's pattern cites it and keeps only the steps specific to a use case.
