---
pattern_uuid: 5a7632a3-ee2c-4599-9d9c-a153b782e867
pattern_slug: product-targets-questions
title: "Questions That Draw Out a Product's Targets"
record_schema_version: 1
scope: repository
standing: active
pattern_type: question-set
related_records:
  - {record_kind: decision, record_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e, record_title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"}
---

# Questions That Draw Out a Product's Targets

## Applies To

The questions whose answers fill `products/{product_slug}/targets.yaml` (`pattern:product-targets-file`), one per field. They are put to the member who selects the product's posture, when its targets are first stated and whenever one changes. Who states them and how a change is treated: `guideline:product-targets`. Why: `decision:2026-12-08-a-product-states-its-targets-run-cost-ceiling-and-load`.

## Shape

Every question is closed: it names the form of a valid answer, and an answer not in that form is asked again, never estimated.

| # | Question | Fills | A valid answer |
| --- | --- | --- | --- |
| 1 | What load is the product planned for now, and at its growth target? Is any other load worth naming? | `loads` | Each load with its numbers: members, requests, records, data held |
| 2 | Is the product mostly idle, spiky or steady? | `traffic_pattern` | One of the three |
| 3 | At which load must what be measured, and what number must it meet? | `targets` | Each target as a load, a measure and a number; or "none" |
| 4 | What would show the idea is worth investing in, by what number, read by what date? | `success_measure` | A measure, a number and a date; asked only under a posture that tests an idea, such as `experimental` |
| 5 | What is the most the product may cost to run in a month, in which currency, at each load, and with no use at all? | `run_cost_ceiling` | A currency and an amount for `idle` and for each load |
| 6 | In how many weeks must the first version be in use? | `time_to_first_version_weeks` | A whole number of weeks |

### When the Asking Is Done

Every field the file needs holds a valid answer. A field still missing stays missing: nothing assumes it, and a choice that depends on it is put to the member as a question (`guideline:product-targets` § Stating and Changing Them).

## Example

- **1.** "About 200 members now and 5,000 within a year." Asked again for the other numbers: "At most 2 requests a second and 10,000 records now; 40 a second and 1,000,000 records at the growth target."
- **5.** "Cheap." Asked again: "USD: 5.00 idle, 20.00 now, 150.00 at the growth target."
- **6.** "Soon." Asked again: "3 weeks."

With questions 2 to 4 answered too, the answers fill the example in `pattern:product-targets-file`.
