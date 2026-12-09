---
backlog_item_uuid: c8b42913-4582-4f76-9d65-7fb124a97132
backlog_item_slug: share-the-targets-questions-with-design
title: "Share the targets questions between engines"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "Another engine asks a member for any of the numbers a product's targets file holds"
concerns: [standards-packages]
related_records:
  - {record_kind: pattern, record_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867, record_title: "Questions That Draw Out a Product's Targets"}
---

# Share the targets questions between engines

## What

`pattern:product-targets-questions` asks the member for a product's loads, traffic pattern, targets, success measure, run-cost ceiling and time to first version. An engine that chooses how to build a product, such as design choosing a stack, needs the same numbers, and asks for them where the targets file does not hold them.

## Why It Matters

Two question sets for one file drift, and a member could be asked the same thing twice in different words.

## Context to Resume

- An engine cites only the kernel and the standards it selects (`decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`), so a question set two engines use lives in a standard module both select.
- The closed-question rule (an answer not in the valid form is asked again, never estimated) is stated in `pattern:product-targets-questions` § Shape.

## Intended Shape

The question set, with `pattern:product-targets-file`, moves to a standard module both engines select; an engine asks only what the file does not already answer.
