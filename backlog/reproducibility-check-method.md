---
backlog_item_uuid: f32b0e92-688e-47f3-a905-a9390193ef09
backlog_item_slug: reproducibility-check-method
title: "What the reproducibility check on a use case costs"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Writing the engine's first standards, 2026-11-27"
trigger: "The first use case written under these standards"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
---

# What the reproducibility check on a use case costs

## What

`decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour` checks reproducibility by two blind restatements of the use case, as one part of the full guardrail battery. When it runs and on which readers are ruled (2026-11-27); what remains open is what it costs and what it misses.

## Why It Matters

Too costly and the engine is slower than writing by hand; misses that are never counted cannot be fixed.

## Context to Resume

- Ruled 2026-11-27: the full battery, this check included, runs on every result once this engine completes its portion of a request and before its branch merges to the request branch. The readers are Haiku and Sonnet, per the kernel's explain-back guardrail.
- Measurement that costs tokens or time is an advanced opt-in; this engine has opted in (2026-11-26).
- No cost of a Product run has been measured.
- Running the battery in chunks, one use case at a time, is a post-launch optimization, not part of this item.
- Open: what happens when rounds of `pattern:independent-reader-reproducibility` never reach agreement, for example a difference that comes from a reader's model rather than the text; one option is to put the difference to the member.

## Intended Shape

Run the check on the first use cases, record its cost and every difference found with its cause, and report both to the maintainer.
