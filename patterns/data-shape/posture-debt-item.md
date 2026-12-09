---
pattern_uuid: f558909b-55c8-4aba-956f-1db98b1595bc
pattern_slug: posture-debt-item
title: "A Posture Debt Item"
record_schema_version: 1
scope: repository
standing: active
pattern_type: data-shape
related_records:
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# A Posture Debt Item

## Applies To

The backlog item that records one shortcut a posture allows and the shipped `long-term` posture does not, in the workspace that holds the product's records. Whichever engine takes the shortcut writes it, in the same change; whoever pays or retires the debt reads it. When one is owed, when it is reopened and when it is retired: `guideline:postures` § Recording Posture Debt. Why: `decision:2026-12-06-each-product-selects-a-posture`.

## Shape

A backlog item from `templates/records/backlog.template.md`, with `categories: [debt]`, whose parts hold:

| Part | Holds |
| --- | --- |
| § What | The shortcut taken, and what `long-term` would have required instead |
| § Intended Shape | What the rebuild must produce, precise enough that a session can build it without rediscovering the choice |
| `trigger` | What reopens it, chosen as `guideline:postures` § Recording Posture Debt says |
| § Why It Matters | What the product cannot do, or risks, until the debt is paid |

## Example

The UUIDs are placeholders; a real item's are minted by the record tool.

```markdown
---
backlog_item_uuid: 00000000-0000-4000-8000-000000000000
backlog_item_slug: loans-kept-in-one-file
title: "Loans are kept in one file, not a database"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [debt]
discovered_on: 2026-12-09
discovered_by: "Taken under the experimental posture"
trigger: "The product moves to long-term, or more than 50 members use it weekly"
concerns: [efficiency]
related_records:
  - {record_kind: decision, record_uuid: 00000000-0000-4000-8000-000000000001, record_title: "The library product starts under the experimental posture"}
---

# Loans are kept in one file, not a database

## What

Loans are written to one JSON file the service rewrites on each change. `long-term` would have required a database with conditional writes.

## Why It Matters

Two renewals at once can lose one of them; past a few hundred members, rewriting the file slows every change.

## Context to Resume

Taken under `experimental` to ship within the three weeks the product's targets give.

## Intended Shape

Loans in a database table keyed by loan, each renewal a conditional write on the loan's version, with the file's records migrated once.
```

## Conformance Question

> Is the item a `debt` backlog item whose § What names the shortcut and what `long-term` would have required, whose § Intended Shape states the rebuild's result, whose `trigger` names what reopens it, and whose § Why It Matters states the gap meanwhile?
