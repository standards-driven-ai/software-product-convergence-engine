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
  - {record_kind: pattern, record_uuid: f558909b-55c8-4aba-956f-1db98b1595bc, record_title: "A Posture Debt Item"}
  - {record_kind: pattern, record_uuid: 7c2d9cf5-300b-4d2a-8008-d82339a59fe5, record_title: "Taking In a Request"}
governed_by:
  - {record_kind: decision, record_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae, record_title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"}
---

# Product Pattern Conformance

Does every instance of one of this engine's patterns that the change adds or alters, and every instance of a pattern the change alters, answer yes to that pattern's Conformance Question?

## Checklist

- **Find the instances.** Each added or changed instance of a pattern below, where the line below places it. An instance the change does not touch is not reviewed, unless its pattern changed.
- **Ask each its pattern's Conformance Question**, answered from the instance and the pattern alone, with the pattern read as it stands in the change:
  - a posture entry, in a postures registry such as `registries/postures.md`: `pattern:posture-entry`;
  - `products/{product_slug}/posture.yaml`: `pattern:product-posture-file`;
  - `products/{product_slug}/targets.yaml`: `pattern:product-targets-file`;
  - a backlog item with `categories: [debt]` taken under a product's posture: `pattern:posture-debt-item`;
  - a use case this engine produced from a request or took in as supplied, with the sources it cites: `pattern:request-intake`.
- **Not covered:** `pattern:use-case-intent-questions`, `pattern:product-targets-questions` and `pattern:independent-reader-reproducibility` have no Conformance Question, because their runs leave no record a check can read (`backlog:check-the-asking-and-reader-check-once-recorded`).
- **A changed pattern** is checked against its instances in the repository too: an instance that answered yes before the change and no after it is a finding on the pattern's change, unless the change updates the instance.

## Findings

Per `pattern:review-findings`. An instance that answers no is `violation`, naming the instance, the pattern and the part of the question it fails. An instance whose answer the instance and the pattern cannot settle is `escalation`.
