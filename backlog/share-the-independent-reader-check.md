---
backlog_item_uuid: a175dc48-eae7-49da-a221-058e9c7e7367
backlog_item_slug: share-the-independent-reader-check
title: "Share the independent-reader check between engines"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by_record: {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
trigger: "Another engine checks its results by independent readers and states that check as a pattern"
concerns: [guardrails]
related_records:
  - {record_kind: pattern, record_uuid: fa26546e-336c-4e1b-8415-f5e84be576cb, record_title: "Checking a Use Case by Two Independent Readers"}
  - {record_kind: guideline, record_uuid: 0cafe681-26be-436b-8008-6dda37d766b4, record_title: "Writing and Checking a Use Case"}
---

# Share the independent-reader check between engines

## What

`pattern:independent-reader-reproducibility` checks a use case by two blind readers. The procedure is not specific to use cases: any engine that checks a result by readers restating it would carry out the same steps on its own result.

## Why It Matters

Once a second engine states the same procedure, two statements of it drift: a fix to how differences are traced, or how readers are paired, reaches one engine and not the other.

## Context to Resume

- Found while making this engine's guidelines into patterns: `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.
- An engine cites only the kernel and the standards it selects (`decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards`), so a procedure two engines share lives in the kernel (it ties to `guardrail:explain-back`) or in a standard module each selects.
- `backlog:reproducibility-check-method` keeps what the check costs and misses, which a shared procedure would measure once.

## Intended Shape

One `repeatable-procedure` pattern, parameterized by the result read and what the readers restate, in the kernel or a shared module; this engine's pattern gives way to it, and `guideline:use-cases` § The Checks cites it with this engine's restatement items.
