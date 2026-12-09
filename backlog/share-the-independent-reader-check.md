---
backlog_item_uuid: a175dc48-eae7-49da-a221-058e9c7e7367
backlog_item_slug: share-the-independent-reader-check
title: "Share the independent-reader check with design and implementation"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [improvement]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "Design or implementation writes its own reader check (design's C11, implementation's convergence trial) as a pattern"
concerns: [guardrails]
related_records:
  - {record_kind: pattern, record_uuid: fa26546e-336c-4e1b-8415-f5e84be576cb, record_title: "Checking a Use Case by Two Independent Readers"}
  - {record_kind: guideline, record_uuid: 0cafe681-26be-436b-8008-6dda37d766b4, record_title: "Writing and Checking a Use Case"}
---

# Share the independent-reader check with design and implementation

## What

`pattern:independent-reader-reproducibility` is this engine's procedure for two blind readers restating a use case. Design's check C11 and implementation's convergence trial carry out the same steps on their own results, each stated in its own words.

## Why It Matters

Three statements of one procedure drift: a fix to how differences are traced, or how readers are paired, reaches one engine and not the others.

## Context to Resume

- Engines cite only the kernel and the standards they select, so one engine cannot cite another's pattern; a shared procedure lives in the kernel (it ties to `guardrail:explain-back`) or in a standard module each engine selects.
- `backlog/reproducibility-check-method.md` keeps what the check costs and misses, which a shared procedure would measure once for all three.

## Intended Shape

One `repeatable-procedure` pattern, parameterized by the result read and what the readers restate, in the kernel or a shared module; this engine's pattern is retired in favour of it, and `guideline:use-cases` § The Checks cites it with this engine's restatement items.
