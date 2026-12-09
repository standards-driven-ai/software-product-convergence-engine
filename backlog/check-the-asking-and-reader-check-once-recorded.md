---
backlog_item_uuid: adec17fb-2c7a-46f3-acd7-b4eecf14bc45
backlog_item_slug: check-the-asking-and-reader-check-once-recorded
title: "Check the asking and the reader check once their runs are recorded"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by_record: {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
trigger: "The kernel's request record holds a request's intents and its intake and check attestations"
concerns: [guardrails]
related_records:
  - {record_kind: pattern, record_uuid: 326f72eb-07e8-415f-ac1a-0955b262676a, record_title: "Questions That Draw Out a Use Case's Intent"}
  - {record_kind: pattern, record_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867, record_title: "Questions That Draw Out a Product's Targets"}
  - {record_kind: pattern, record_uuid: fa26546e-336c-4e1b-8415-f5e84be576cb, record_title: "Checking a Use Case by Two Independent Readers"}
---

# Check the asking and the reader check once their runs are recorded

## What

`pattern:use-case-intent-questions`, `pattern:product-targets-questions` and `pattern:independent-reader-reproducibility` say what is asked or done and when it is done, but a run of each leaves no record a check can read: the asking happens in conversation, and the two readers' restatements are not kept. So none of them has a Conformance Question, and `guardrail:product-pattern-conformance` does not cover them.

## Why It Matters

A targets field estimated instead of asked, an intent restated without the member, or a use case put to the member before its readers agreed reads the same in the result as one done properly; only a use case's citation of its request (`pattern:request-intake`'s Conformance Question) catches part of it.

## Context to Resume

- Found while making this engine's guidelines into patterns: `decision:2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns`.
- The kernel plans a request record holding the request, its intents and its intake and check attestations: `backlog:request-record`.
- Once its runs are recorded, the reader check may be a `procedure` rather than a `repeatable-procedure`, since the kernel's `registry:pattern-types` makes steps with a record of each run a `procedure`.

## Intended Shape

Once the request record exists, each of the three patterns gains a Conformance Question asked of the recorded run (each question asked or answered from a named record and the done condition met; the readers' restatements agreed), and `guardrail:product-pattern-conformance` asks it.
