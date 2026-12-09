---
guideline_uuid: f631b6c0-cd15-4aa6-93d0-0130371bf1be
guideline_slug: postures
title: "Product Postures"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
---

# Product Postures

What a posture states, how a workspace overrides a shipped posture or adds its own, how a product's posture is selected, changed and read, and how the shortcuts a posture allows are kept. Read it before defining, selecting or changing a posture, before making any choice that depends on one, and whenever work cuts a corner a posture allows. The postures this engine ships are `registry:postures`'s. Why: `decision:2026-12-06-each-product-selects-a-posture`.

## The Shape of a Posture

A posture has the shape the kernel's `guideline:postures` gives every engine's postures (§ The Shape of a Posture there): one entry in a registry of postures, named for its goal. This engine's entries follow `pattern:posture-entry`, which applies that shape to a product's posture.

## Overriding and Adding Postures

1. **A workspace defines postures in its own `registries/postures.md`**, in the workspace that holds the products' records, in the shape of `pattern:posture-entry`. Its opening sentence cites the workspace Decision that backs its entries, as every vocabulary does.
2. **An entry whose value is a shipped posture's overrides it** for every product in that workspace. It carries `Overrides`, restates every field, and replaces the shipped entry whole: no field of the shipped entry survives beside it. A later change to the shipped entry does not reach it; whoever updates the engine reads the shipped change and decides whether the override follows.
3. **An entry with a new value adds a posture** for the products of that workspace only. It never reuses a shipped value with another meaning.
4. **No workspace posture loosens a rule an engine's standards hold in every posture** (§ How Engines Read It, rule 2). What it does not do may be stricter than the shipped entry's, never laxer than what every posture forbids.
5. **The postures in force for a product** are the workspace's entries, then each shipped entry the workspace does not override.

## Selecting a Posture

1. **A product's posture is the `posture` field** of `products/{product_slug}/posture.yaml`, in the workspace that holds the product's records: one value among the postures in force for it (§ Overriding and Adding Postures, rule 5).
2. **The member who confirms the product's use cases selects it**, and may change it at any time; the commit that changes it states the reason.
3. **With no posture selected, nothing assumes one:** a choice that depends on the posture is put to the member as a question.

## How Engines Read It

1. **Every engine working on a product** (this one, design, implementation, the steward when it orders work) reads the product's posture, from the workspace's entry where one overrides the shipped one, and chooses by it wherever its own standards offer a choice that depends on it. An engine whose standards offer none ignores it.
2. **A posture sets defaults within an engine's standards.** It never loosens a rule those standards hold in every posture; each engine's standards say which of their choices vary by posture.

## Recording Posture Debt

1. **Every shortcut or accepted trade-off a posture allows and the shipped `long-term` posture does not is recorded as a backlog item of kind `debt`** in the workspace that holds the product's records, in the same change that takes it. Under the shipped postures, that is every shortcut taken under `experimental`. A shortcut with no item is not allowed, whichever engine takes it.
2. **The item states four things:**
   - **What was cut** (§ What): the shortcut, and what `long-term` would have required instead.
   - **The defined target** (§ Intended Shape): what the rebuild must produce, precise enough that a session can build it without rediscovering the choice.
   - **The trigger that reopens it** (the `trigger` field): for example, the experiment showing the idea is worth investing in, or the product moving to `long-term`; an earlier trigger where the gap could bite sooner.
   - **The known gap meanwhile** (§ Why It Matters): what the product cannot do, or risks, until the debt is paid.
3. **When the product moves to `long-term`**, every open posture debt item is reopened, and what was built under the earlier posture is rebuilt to the items' targets; the maintenance burden is carried only until then. An item is retired by deleting it in the change that pays it.
4. **When an experiment shows the idea is not worth investing in**, the product is set down, and its open debt items are retired with it.

No lint check enforces the shape or the debt yet: the pinned kernel's `engine-lint` reads neither a registry's sections nor a product's records, and none of this engine's own guardrails (`guardrails/`) reviews them yet.
