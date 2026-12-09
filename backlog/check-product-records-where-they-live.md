---
backlog_item_uuid: 1d674507-a006-4f05-a600-cf0bee179ed0
backlog_item_slug: check-product-records-where-they-live
title: "Check a product's records where they live"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "The kernel lets a workspace select an engine's guardrails, or this engine's product-record patterns move to a standard module a workspace selects"
concerns: [guardrails]
related_records:
  - {record_kind: guardrail, record_uuid: 9339df89-cf99-489a-8126-11955ba7609f, record_title: "Product Pattern Conformance"}
  - {record_kind: pattern, record_uuid: e724617b-aa69-4229-9cce-723861a14813, record_title: "A Product's Posture File"}
  - {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"}
---

# Check a product's records where they live

## What

`guardrail:product-pattern-conformance` asks the Conformance Question of `pattern:product-posture-file`, `pattern:product-targets-file` and `pattern:request-intake` of each instance in a change, but those instances (`products/{product_slug}/posture.yaml`, `targets.yaml`, use cases) live in a workspace, never in this repository. A workspace's battery runs only the kernel's guardrails, its selected standard modules' and its own, so the guardrail runs today only on posture entries in this engine's `registry:postures`.

## Why It Matters

A posture file naming a posture not in force, a targets file missing its `idle` ceiling, or a use case with a statement no source supports passes unchecked to design, which chooses from it.

## Context to Resume

- The kernel reads a repository's guardrails from its own `guardrails/` and its selected modules (`convergence_engine_kernel.review.guardrails.available_guardrails`, kernel pinned in `pyproject.toml`).
- `backlog/lint-enforces-the-posture-shortcut-rule.md` is the same gap for posture debt items, and may close by the same means.
- Options: the kernel lets a workspace select the guardrails of an engine it works with; or these patterns and the guardrail move to a standard module that a workspace holding products selects.

## Intended Shape

In a workspace holding a product's records, the battery asks each changed posture file, targets file and use case its pattern's Conformance Question, and a `no` is a `violation`.
