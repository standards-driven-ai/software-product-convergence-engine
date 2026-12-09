---
pattern_uuid: 20cfe83e-8d03-4560-b674-6ade239466f4
pattern_slug: posture-entry
title: "A Posture Entry"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# A Posture Entry

## Applies To

One posture in a registry of postures: this engine's `registry:postures`, or a workspace's own `registries/postures.md`. The registry's author writes it; every engine working on a product reads it to choose by the product's posture (`guideline:postures`).

## Shape

An entry is a row in its registry's table and a section headed by its value. The row gives the value, the name and the goal; the section gives every field below, in this order, each filled. A field that would hold several points is a list.

- **Value:** the slug a product's `posture.yaml` names; lowercase words joined by hyphens, never reused for another meaning.
- **Name:** what people call it.
- **Goal:** what a product built under it is for, in one sentence.
- **Rationale:** why that goal is served by the approach below.
- **What it does:** the choices it makes by default wherever an engine's standards offer one.
- **What it does not do:** what it never allows, even where it would serve the goal.
- **Advantages** and **Disadvantages:** what a product gains and gives up under it.
- **Excels in** and **Suboptimal for:** the situations it suits, and those another posture would serve better.

The entry, copied for each new posture:

```markdown
| `{value}` | {Name} | {Goal} |

## `{value}`

- **Name:** {Name}
- **Goal:** {Goal}
- **Rationale:** {why the goal is served by this approach}
- **What it does:**
  - {a default choice}
- **What it does not do:**
  - {what it never allows}
- **Advantages:**
  - {what a product gains}
- **Disadvantages:**
  - {what a product gives up}
- **Excels in:**
  - {a situation it suits}
- **Suboptimal for:**
  - {a situation another posture serves better}
- **Overrides:** {in a workspace only: the shipped value this entry replaces; left out for a posture the workspace adds}
```

## Example

The `long-term` and `experimental` entries in `registry:postures`.

## Conformance Question

> Does the entry have a table row with its value, name and goal, and a section headed by its value that fills every field in the order above, with `Overrides` only in a workspace's entry?
