---
guideline_uuid: fd6cefa2-6fb4-4b08-bbdc-9014f97c1c63
guideline_slug: product-targets
title: "A Product's Targets"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e, record_title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"}
---

# A Product's Targets

How a product states the numbers every engine working on it needs before choosing how to build it: its targets, its success measure, its loads, its run-cost ceiling and its time to first version. Read it before stating or changing them, and before any choice that depends on them. Why: `decision:2026-12-08-a-product-states-its-targets-run-cost-ceiling-and-load`.

## Where They Live

1. **A product's targets are `products/{product_slug}/targets.yaml`**, beside its `posture.yaml`, in the workspace that holds the product's records, in the shape `pattern:product-targets-file` gives.
2. **They belong to two of this engine's domains:** the targets, success measure, loads and time to first version to Discovery; the run-cost ceiling to Viability (`guideline:scope-and-results`).
3. **They are the product's own, never the group's.** The group's goals, efforts, order across products and the decision to fund stay with the group. A product's targets serve the group's goals; they do not restate them.

## Stating and Changing Them

1. **The member who selects the product's posture states them**, and may change them at any time; the commit that changes them states the reason.
2. **Every field is asked as a closed question**: a load with its numbers, a measure with its number, an amount a month at each load, a number of weeks. An answer without a number is asked again, never estimated.
3. **With a field missing, nothing assumes it:** a choice that depends on it is put to the member as a question.
4. **A change is an input change for every engine that relied on them,** which reviews what it chose from them by its own standards.

## How Engines Read Them

Every engine working on the product reads the file where its standards depend on any of these numbers, and chooses within them. No engine writes to it.

No lint check enforces the shape yet: the pinned kernel's `engine-lint` does not read a product's records, and none of this engine's own guardrails reviews them yet.
