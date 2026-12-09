---
pattern_uuid: e724617b-aa69-4229-9cce-723861a14813
pattern_slug: product-posture-file
title: "A Product's Posture File"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# A Product's Posture File

## Applies To

`products/{product_slug}/posture.yaml`, beside the product's `targets.yaml` (`pattern:product-targets-file`), in the workspace that holds the product's records. The member who confirms the product's use cases writes it when selecting the product's posture; every engine working on the product reads it to choose by that posture. Who selects it, when it changes and how engines read it: `guideline:postures`. Why: `decision:2026-12-06-each-product-selects-a-posture`.

## Shape

| Field | Holds | Present |
| --- | --- | --- |
| `posture` | The product's posture: one value among the postures in force for it, a shipped value from `registry:postures` or one the workspace's `registries/postures.md` adds (`guideline:postures` § Overriding and Adding Postures, rule 5) | Always |

The file is absent until a posture is selected. Never in it: the reason for a change (the commit that changes the file states it), a posture's definition (its registry entry, `pattern:posture-entry`), the product's numbers (`targets.yaml`), a person's name.

## Example

```yaml
posture: experimental
```

## Conformance Question

> Does the file hold only `posture`, whose value is a shipped posture or one the workspace's postures registry adds?
