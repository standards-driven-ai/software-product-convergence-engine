---
backlog_item_uuid: 02336170-c8b8-48dc-a1ef-be360ab8fe6b
backlog_item_slug: share-the-intake-skeleton
title: "Share one intake skeleton between engines"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "A second engine writes its intake as a repeatable-procedure pattern (design's use-case intake, after its app standards import merges)"
concerns: [session-conduct]
related_records:
  - {record_kind: pattern, record_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5, record_title: "Taking In a Request"}
---

# Share one intake skeleton between engines

## What

`pattern:request-intake` takes a request in: record it as received, restate it, answer from records before asking, never invent, write, check, confirm. Design's use-case intake and implementation's design intake follow the same skeleton with their own checks.

## Why It Matters

The skeleton is where engines converge or diverge on the same request; three wordings of it invite three behaviours.

## Context to Resume

- Design's intake sits in a guideline a staged import also changes; its conversion waits for that import to merge.
- The kernel request record is planned to hold a request's intents and intake attestations (`decision:2026-11-27-product-takes-in-a-members-intent`).

## Intended Shape

A kernel `repeatable-procedure` for taking in an input, with named points where an engine adds its own checks; this engine's pattern cites it and keeps only the steps specific to a use case.
