---
backlog_item_uuid: c8b42913-4582-4f76-9d65-7fb124a97132
backlog_item_slug: share-the-targets-questions
title: "Share the targets questions between engines"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by_record: {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
trigger: "Another engine asks a member for any of the numbers a product's targets file holds"
concerns: [standards-packages]
related_records:
  - {record_kind: pattern, record_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867, record_title: "Questions That Draw Out a Product's Targets"}
---

# Share the targets questions between engines

## What

`pattern:product-targets-questions` asks the member for a product's loads, traffic pattern, targets, success measure, run-cost ceiling and time to first version. This engine's `decision:2026-12-08-a-product-states-its-targets-run-cost-ceiling-and-load` § Consequences expects design's stack selection to read the file, and a session choosing a stack to ask for the numbers until a product has one.

## Why It Matters

Two question sets for one file drift, and a member could be asked the same thing twice in different words.

## Context to Resume

- Found while making this engine's guidelines into patterns: `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.
- An engine cites only the kernel and the standards it selects (`decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`), so a question set two engines use lives in a standard module both select.
- The closed-question rule is stated in `pattern:product-targets-questions` § Shape.

## Intended Shape

The question set, with `pattern:product-targets-file`, moves to a standard module both engines select; an engine asks only what the file does not already answer.
