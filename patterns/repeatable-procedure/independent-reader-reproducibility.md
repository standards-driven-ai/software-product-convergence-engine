---
pattern_uuid: fa26546e-336c-4e1b-8415-f5e84be576cb
pattern_slug: independent-reader-reproducibility
title: "Checking a Use Case by Two Independent Readers"
record_schema_version: 1
scope: repository
standing: active
pattern_type: repeatable-procedure
related_records:
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
---

# Checking a Use Case by Two Independent Readers

## Applies To

The reproducibility check this engine adds to the guardrail battery on a use case it writes or takes in (`guideline:use-cases` § The Checks): a model-run check that the use case is precise enough for independent readers to derive the same behaviour. The session producing the use case carries it out; the two readers are agents, paired on different models as the kernel's `guardrail:explain-back` pairs its readers. What it costs and misses is still open: `backlog/reproducibility-check-method.md`. Why: `decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour`.

## Shape

1. **Give each reader only the use case**: no request, intent, conversation or other reader's output.
2. **Each reader restates** the use case's flows, its acceptance and quality criteria, and the order of steps wherever order changes the outcome.
3. **Compare the two restatements**, item by item: each flow, each criterion, each stated order.
4. **Trace every difference to the passage in the use case that allowed it.** Every difference is a defect in the use case.
5. **Fix that passage.** A difference is never resolved by picking one reader's version.
6. **Run the check again** on the changed use case, from step 1, until the two restatements agree. The check passes then, and only then.

## Example

Reader A restates `AC-2` as "the due date of the renewed loan becomes 21 days after today"; reader B as "the due date moves 21 days later". The passage "its due date is extended by 21 days" allowed both. It is fixed to "its due date becomes 21 days after today", and the check runs again; both readers now restate it the same way, and no other difference remains, so the check passes.

## Conformance Question

> For a use case put to a member, did a reproducibility check with two readers on different models end with restatements that agree, every earlier difference fixed in the use case's text rather than by choosing a reader's version?
