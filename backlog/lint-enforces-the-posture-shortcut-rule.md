---
backlog_item_uuid: 69e2641f-36bb-4a92-87ce-ad9e493ea022
backlog_item_slug: lint-enforces-the-posture-shortcut-rule
title: "Lint enforces the posture shortcut rule"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Repinning the kernel for launch, 2026-12-09"
trigger: "The pinned kernel's engine-lint can read a product's records and a registry's sections"
concerns: [guardrails]
related_records:
  - {record_kind: guideline, record_uuid: f631b6c0-cd15-4aa6-93d0-0130371bf1be, record_title: "Product Postures"}
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# Lint enforces the posture shortcut rule

## What

`guideline:postures` § Recording Posture Debt requires every shortcut a posture allows and `long-term` does not to be recorded as a `debt` backlog item in the same change that takes it. Nothing checks it: the rule holds only as far as each session reads and follows the guideline.

## Why It Matters

A shortcut taken with no debt item is invisible when the product moves to `long-term`, so it is never rebuilt and its maintenance burden is never retired.

## Context to Resume

- `guideline:postures` (closing paragraph) records the gap: the pinned kernel's `engine-lint` does not read a product's records, and `guardrail:product-pattern-conformance`, which asks a debt item `pattern:posture-debt-item`'s Conformance Question, cannot reach a workspace (`backlog:check-product-records-where-they-live`). Neither checks that a shortcut has an item at all.
- The shape of a posture is the kernel's `guideline:postures`; this engine's entries follow `pattern:posture-entry`.

## Intended Shape

A lint check (or a rule-based guardrail where lint cannot see the change) that, in a workspace holding a product's records, fails a change taking a shortcut under a posture other than `long-term` unless the same change adds a `debt` backlog item stating what was cut, the defined target, the trigger and the known gap.
