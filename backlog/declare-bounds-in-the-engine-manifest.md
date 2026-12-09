---
backlog_item_uuid: 274b728b-94dc-43df-b0b4-e700c13693a6
backlog_item_slug: declare-bounds-in-the-engine-manifest
title: "Declare the engine's bounds in its manifest"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "The review battery, on listing the produced result kind"
trigger: "The kernel's engine manifest allows a bounds field"
concerns: [decision-records]
related_records:
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
---

# Declare the engine's bounds in its manifest

## What

The engine's manifest lists the result kind it produces, `use-case`, but not its bounds: what it will not do (`guideline:scope-and-results` § What Is Outside).

## Why It Matters

Until the bounds are in the manifest, a steward routing by result kind cannot see what this engine refuses, so an ask outside its bounds is routed here and bounced instead of brought to the member.

## Context to Resume

The kernel's `decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards` § Consequences rules that the manifest gains `bounds`; `decision:2026-11-27-what-product-produces-and-its-bounds` § Challenge Statement names this engine's. The kernel's engine identity (`artifact-types/registry.md` § Engine Identity) has no bounds field yet, so lint (`ENGINE_IDENTITY`) refuses one. Found by the review battery when `produced_result_kinds` was filled.

## Intended Shape

Once the kernel defines the field: `engine.yaml` carries the bounds the Decision states, and `guideline:scope-and-results` § What Is Outside points to the field rather than restating it.
