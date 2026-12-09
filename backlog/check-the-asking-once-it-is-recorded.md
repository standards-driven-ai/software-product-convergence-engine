---
backlog_item_uuid: adec17fb-2c7a-46f3-acd7-b4eecf14bc45
backlog_item_slug: check-the-asking-once-it-is-recorded
title: "Check the asking once a request record holds it"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "Converting guidelines to patterns, 2026-12-09"
trigger: "The kernel's request record holds a request's intents and intake attestations"
concerns: [guardrails]
related_records:
  - {record_kind: pattern, record_uuid: 326f72eb-07e8-415f-ac1a-0955b262676a, record_title: "Questions That Draw Out a Use Case's Intent"}
  - {record_kind: pattern, record_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867, record_title: "Questions That Draw Out a Product's Targets"}
---

# Check the asking once a request record holds it

## What

`pattern:use-case-intent-questions` and `pattern:product-targets-questions` say what is asked and when the asking is done, but the asking leaves no record a check can read, so neither has a Conformance Question and no guardrail checks that a question was asked rather than answered by assumption.

## Why It Matters

A targets field estimated instead of asked, or an intent restated without the member, reads the same in the result as one the member stated; only the source trail of a use case (`pattern:request-intake`'s Conformance Question) catches part of it.

## Context to Resume

- `decision:2026-11-27-product-takes-in-a-members-intent` notes that a kernel request record is planned to hold the request, its intents and the intake attestations.
- A question set's instance is the asking itself, which today leaves no file a check can read.

## Intended Shape

Once the request record exists, each question set gains a Conformance Question asked of it (each question asked or answered from a named record, the done condition met), and `guardrail:product-pattern-conformance` asks it.
