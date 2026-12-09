---
backlog_item_uuid: c8b42913-4582-4f76-9d65-7fb124a97132
backlog_item_slug: share-the-targets-questions-with-design
title: "Share the targets questions with design's stack selection"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "Design converts its stack-selection inputs to a question-set pattern"
concerns: [standards-packages]
related_records:
  - {record_kind: pattern, record_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867, record_title: "Questions That Draw Out a Product's Targets"}
---

# Share the targets questions with design's stack selection

## What

Design's stack selection asks for the same numbers `pattern:product-targets-questions` asks for (loads, traffic pattern, targets, run-cost ceiling, time to first version), reading them from the product's targets file and asking for them at selection where the file does not hold them (§ Inputs of design's stack-selection guideline).

## Why It Matters

Two question sets for one file drift, and a member could be asked the same thing twice in different words.

## Context to Resume

- An engine cannot cite another engine's pattern; a shared question set lives in a standard module both select.
- The closed-question rule (an answer without a number is asked again, never estimated) is stated in `guideline:product-targets` and in design's stack selection.

## Intended Shape

The question set, with `pattern:product-targets-file`, moves to a standard module both engines select; design asks only what the file does not already answer.
