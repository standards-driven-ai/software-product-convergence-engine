---
guardrail_uuid: 9339df89-cf99-489a-8126-11955ba7609f
guardrail_slug: product-pattern-conformance
title: "Product Pattern Conformance"
record_schema_version: 1
standing: active
review_pass: checklist
enforces:
  - {record_kind: pattern, record_uuid: 20cfe83e-8d03-4560-b674-6ade239466f4, record_title: "A Posture Entry"}
  - {record_kind: pattern, record_uuid: e724617b-aa69-4229-9cce-723861a14813, record_title: "A Product's Posture File"}
  - {record_kind: pattern, record_uuid: 42681833-05a0-4507-99ea-d7a99125e044, record_title: "A Product's Targets File"}
  - {record_kind: pattern, record_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5, record_title: "Taking In a Request"}
---

# Product Pattern Conformance

Does every instance of one of this engine's patterns that the change adds or alters answer yes to that pattern's Conformance Question?

## Checklist

- **Find the instances.** Each added or changed instance of a pattern below, at the home the pattern's Applies To names. An instance the change does not touch is not reviewed.
- **Ask each its pattern's Conformance Question**, answered from the instance and the pattern alone, with the pattern read as it stands in the change:
  - a posture entry, in a postures registry such as `registries/postures.md`: `pattern:posture-entry`;
  - `products/{product_slug}/posture.yaml`: `pattern:product-posture-file`;
  - `products/{product_slug}/targets.yaml`: `pattern:product-targets-file`;
  - a use case under `use-cases/`, with the sources it cites: `pattern:request-intake`.
- **A changed pattern** is checked against its instances in the repository too: an instance that answered yes before the change and no after it is a finding on the pattern's change, unless the change updates the instance.

## Findings

Per `pattern:review-findings`. An instance that answers no is `violation`, naming the instance, the pattern and the part of the question it fails. An instance whose answer the instance and the pattern cannot settle is `escalation`.
