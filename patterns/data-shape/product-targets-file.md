---
pattern_uuid: 42681833-05a0-4507-99ea-d7a99125e044
pattern_slug: product-targets-file
title: "A Product's Targets File"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e, record_title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"}
---

# A Product's Targets File

## Applies To

`products/{product_slug}/targets.yaml`, beside the product's `posture.yaml`, in the workspace that holds the product's records. The member who selects the product's posture writes it; every engine working on the product reads it, design first, to choose and later review the product's stack. How it is set, changed and read: `guideline:product-targets`.

## Shape

| Field | Holds | Present |
| --- | --- | --- |
| `loads` | Each load the product is planned for, as `{load_slug, description}`: `load_slug` is `now`, `growth-target`, or another slug the product names; `description` states the load with its numbers (members, requests, records, data held) | Always, with `now` and `growth-target` |
| `traffic_pattern` | How the load arrives: `mostly-idle`, `spiky` or `steady` | Always |
| `targets` | Each target as `{load_slug, measure, target}`: at a load from `loads`, what is measured and the number it must meet | Always; an empty list states that the product has none |
| `success_measure` | What shows the idea is worth investing in, with its number and the date by which it is read | Under a posture that tests an idea, such as `experimental`; else null |
| `run_cost_ceiling` | `{currency, monthly_amounts}`: `currency` an ISO 4217 code; `monthly_amounts` each `{load_slug, amount}`, the most the product may cost to run in a month at that load, `amount` a decimal string. The load slug `idle` is always listed, for the cost with no use at all | Always |
| `time_to_first_version_weeks` | Whole weeks from now until the first version must be in use | Always |

Never in it: a technology, a provider or a vendor's name (those are design's choices, made from this file); the group's own goals, efforts, order across products or funding (the group's); a person's name.

## Example

```yaml
loads:
  - {load_slug: now, description: "About 200 members; at most 2 requests a second; 10,000 records"}
  - {load_slug: growth-target, description: "About 5,000 members within a year; at most 40 requests a second; 1,000,000 records"}
traffic_pattern: mostly-idle
targets:
  - {load_slug: growth-target, measure: "95th-percentile time to show a page", target: "under 300 ms"}
  - {load_slug: now, measure: "monthly availability", target: "at least 99.5%"}
success_measure: "At least 50 members use it weekly by 2027-03-31"
run_cost_ceiling:
  currency: USD
  monthly_amounts:
    - {load_slug: idle, amount: "5.00"}
    - {load_slug: now, amount: "20.00"}
    - {load_slug: growth-target, amount: "150.00"}
time_to_first_version_weeks: 3
```

## Conformance Question

> Does the file hold every field above, with `now` and `growth-target` among its loads, every `load_slug` it uses defined in `loads` (or `idle` in the ceiling), `idle` in the ceiling, a success measure exactly when the posture tests an idea, and no technology, vendor, group goal or name?
