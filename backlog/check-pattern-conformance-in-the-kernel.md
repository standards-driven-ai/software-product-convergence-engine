---
backlog_item_uuid: 3ce9ad83-7ce4-4dbb-8a6c-438e915dc24a
backlog_item_slug: check-pattern-conformance-in-the-kernel
title: "Check pattern conformance in the kernel, as closed questions"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by_record: {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
trigger: "The kernel accepts a guardrail that asks any pattern's Conformance Question of its instances, or a second engine writes a pattern-conformance guardrail of its own"
concerns: [guardrails]
related_records:
  - {record_kind: guardrail, record_uuid: 9339df89-cf99-489a-8126-11955ba7609f, record_title: "Product Pattern Conformance"}
  - {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
---

# Check pattern conformance in the kernel, as closed questions

## What

`guardrail:product-pattern-conformance` asks a pattern's Conformance Question of each instance. Nothing in it is specific to this engine except where each pattern's instances are found, which each pattern's § Applies To already says. It is also a `checklist` guardrail: a reviewer finds the instances and judges each answer. As a hybrid guardrail (`decision:2026-11-27-hybrid-guardrails-ask-closed-questions-behind-two-gates`), a tool would list the instances, and a reviewer would answer only each closed question the tool could not settle. That form was not weighed when the guardrail was written.

## Why It Matters

Every engine with patterns needs the same check. Each engine writing its own means each words and scopes it differently. As a checklist, finding the instances depends on the reviewer, so two runs over one change can review different instances.

## Context to Resume

- Found by the review of the change that made this engine's guidelines into patterns: `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.
- The kernel's `guideline:engine-guardrails` § The Home says a guardrail every engine needs belongs in the kernel, and one moves up once it needs nothing engine-specific. The move is the kernel's to make; this item tracks it here until a kernel item or pull request takes it over and is linked.
- `backlog:check-product-records-where-they-live` is the neighbouring gap: wherever the guardrail lives, it reaches a product's records only once a workspace can run it.

## Intended Shape

A kernel hybrid guardrail whose deterministic part lists each added or changed instance of every pattern with a Conformance Question, using each pattern's § Applies To. Its reviewer part asks each instance its question. This engine's guardrail is retired, and `.engine-review.yaml` drops it.
