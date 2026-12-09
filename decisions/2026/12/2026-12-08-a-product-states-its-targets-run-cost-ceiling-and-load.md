---
decision_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e
decision_slug: 2026-12-08-a-product-states-its-targets-run-cost-ceiling-and-load
title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
related_records:
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# A product states its own targets, run-cost ceiling, load and time to first version beside its posture

## Challenge Statement

Choosing how a product is built, its stack above all, needs numbers that no record holds: what the product must achieve at what load, what it may cost to run each month (including when nobody uses it), how much load it expects now and at its growth target, and how soon its first version must be in use. A product's requirements live in its use cases and its posture in `posture.yaml`, but `decision:2026-11-27-what-product-produces-and-its-bounds` places goals, efforts and the decision to fund with the group, and the budget it speaks of is work capacity, not running cost. With these numbers missing, a session choosing a stack either assumes them, and two sessions assume differently, or asks for them only once a design has begun, when no other engine can read them. In experiments on choosing stacks, the inputs a session could not read were the ones its choice most depended on: a stated three-week build time was ignored, and a running-cost limit decided whether a product could carry a search service at all.

## Decision

A product states its own targets (with a success measure under a posture that tests an idea), its loads now and at its growth target, how its traffic arrives, its run-cost ceiling at each load with idle included, and its time to first version, in `products/{product_slug}/targets.yaml` beside its `posture.yaml`, in the shape `pattern:product-targets-file` gives. They belong to this engine's Discovery and Viability domains. The member who selects the posture states them; every field is asked with a number, and a missing one is asked, never assumed. They are the product's own: the group's goals, efforts, order across products and funding stay with the group. How they are stated, changed and read: `guideline:product-targets`.

## Rationale

The numbers a stack is chosen against belong to whoever decides what the product is for and what it may cost, which is this engine and the member who sets the product's posture. This engine's purpose already covers what a product costs; the posture is already stated here, per product, and read by every engine; the same member sets both, so the numbers sit beside the posture and are read the same way.

Holding them in Product, not in the design, means every engine can read them before a design exists, and a design is judged against inputs it did not write. If design asked for them at selection and recorded them in its own quality targets, it would own inputs it does not decide, and a later review of the stack would be judging the selection against numbers the selection itself set down.

The split with the group is drawn by whose decision the number is. Funding, goals and the order of work across products are decided for the group as a whole; a product's ceiling and targets are decided for that product, within whatever the group funds. Stating that split keeps the two from being read as one.

A file of its own, rather than fields added to `posture.yaml`, keeps the posture a single choice that can change on its own, while the numbers change on their own schedule. Loads are named once and referred to by slug, so a target and a ceiling at the same load cannot disagree about what the load is. Amounts are decimal strings with a currency, so no figure is rounded on the way in.

**When to revisit:** when a product needs a number this file has no field for; when the kernel or a later Decision gives products a record kind that would hold these better; when the group's goals and a product's targets are found to need one home.

## Options Considered

### Product states them, in a file beside the posture (chosen)

**Advantages**

- The member who sets the posture sets these, in the same place, so one person answers both before any design starts.
- Every engine can read them before a design exists, and a stack is judged against numbers it did not write.
- Product's purpose already includes what a product costs, so no engine gains a responsibility outside its purpose.
- A file of its own changes on its own schedule without touching the posture.
- Named loads let targets and ceilings refer to one definition of each load.

**Disadvantages**

- A new file per product, ratified as a shape with this Decision.
- The split between a product's targets and the group's goals must be stated, or the two will be confused.
- No lint check reads a product's records yet, so the shape is checked by review until one does.

### Design asks at selection and records them in the design

**Advantages**

- No change to this engine.

**Disadvantages**

- Design would own inputs it does not decide.
- No other engine can read them before a design exists.
- A later review of the stack would judge the selection against numbers the selection wrote.

### Fields added to `posture.yaml`

**Advantages**

- One file per product to read.

**Disadvantages**

- The posture stops being a single choice; changing a target would read as a change to the posture.

## Consequences

- `guideline:product-targets` and `pattern:product-targets-file` are added; `guideline:scope-and-results` says the product's own targets are this engine's while the group's goals stay with the group.
- Design's stack selection reads the file; until a product has one, a session choosing a stack asks for the numbers.
- Changing the file is an input change for every engine that relied on it.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
