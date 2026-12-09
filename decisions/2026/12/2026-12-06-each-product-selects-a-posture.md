---
decision_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12
decision_slug: 2026-12-06-each-product-selects-a-posture
title: "Each product selects a posture; two ship, and a workspace may override them or add its own"
record_schema_version: 1
scope: repository
decided_on: 2026-12-06
concerns: [standards-packages, vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Each product selects a posture; two ship, and a workspace may override them or add its own

## Challenge Statement

The same group builds products at different stages. One may be meant to last for years; another may be a test of whether anyone wants an idea at all. Work right for the first wastes money on the second, and work right for the second fails the first. Without a stated posture, two sessions given the same request for a product would weigh care against speed differently, and intake (`guideline:intake` § One Intake, Whichever Way the Request Arrives, step 4) would have nothing to say which trade-offs a member would accept.

## Decision

Every product selects one posture, per product rather than per group, and every shortcut a posture allows beyond what `long-term` allows is recorded as debt when it is taken.

- **This engine ships two postures**, `long-term` and `experimental` (`registry:postures`).
- **Each posture is a structured entry**: a value, a name, a goal, the rationale behind it, what it does, what it does not do, its advantages and disadvantages, and the situations it excels in and is suboptimal for. The entry is a row and a section of a registry, in the shape and from the template `pattern:posture-entry` gives; no new record kind holds it.
- **A workspace may override a shipped posture or add its own**, in a postures registry of its own backed by its own Decision. An override replaces the shipped entry whole; no workspace posture loosens a rule an engine's standards hold in every posture (`guideline:postures` § Overriding and Adding Postures).

How a product selects one, how engines read it, and how shortcuts are recorded: `guideline:postures`.

## Rationale

A posture is a default approach: it tells every engine working on a product how much care, time and cost a choice deserves, and it can be changed when circumstances change. Stated once per product, it gives independent sessions the same answer instead of leaving each to guess, which is the convergence this engine exists for.

Two aims cover the products a group builds today. A product meant to last is built for scalability, availability, durability and maintainability: foundations are laid with care, ideas that are not common industry knowledge are researched or proven by experiment first, and more robust patterns and stacks are chosen. That takes longer and costs more at first, and repays it over the product's life. A product built to test an unproven idea, such as whether it has market fit, needs the opposite: to learn quickly, at a fraction of the cost, whether the idea is worth investing in. There a stack that will not last, maintenance trouble within weeks, no scaling and limited availability are acceptable, but only as trade-offs that buy that speed or saving, never for their own sake. If the experiment shows the idea has no value, it is set down having cost little; if it shows value, the product carries a maintenance burden briefly while it is rebuilt properly. Recording each trade-off as a debt item when it is taken lets that rebuild proceed without rediscovering what was cut: the item's defined target says what to build, its trigger says when, and its known gap says what the product lacks until then. A trade-off left unrecorded would be found only when it failed, which turns a cheap experiment into an expensive rebuild.

Setting the posture per product, rather than once for the group, is what lets one group run a long-lived product and an experiment side by side; a group-wide setting would push every product the same way whatever its stage. Postures made of separately adjustable aspects would allow finer tuning, but no aspect has been named for products yet, so building them now would be guesswork. Naming the two postures for their aim, rather than for qualities such as fast or robust, keeps each name true however the trade-offs it allows change.

Writing each posture out field by field, rather than as a line of meaning, is what lets a session apply one it has never seen: the goal says what the product is for, what it does and does not do say how a choice falls, and the situations it excels in and is suboptimal for say when a member should choose another. The same fields let a member compare two postures side by side before choosing, and make a posture a workspace defines as complete as a shipped one. Holding the entries in a registry keeps them a vocabulary of this engine, read where every other value is read, without asking the kernel for a kind that only postures would use. Letting a workspace override or add postures serves groups whose products sit between the two shipped postures, or who weigh one trade-off differently, without asking this engine to ship a posture for every group; replacing an entry whole, rather than field by field, keeps every posture in force readable in one place.

**When to revisit:** when workspaces commonly define postures between these two, or postures need aspects, each trade-off set on its own; when another engine needs postures of its own in this shape, so that a record kind would serve better than a registry; when the kernel generalizes posture for every engine (its `backlog:posture-per-product`), and this registry and `guideline:postures` then follow the kernel's form.

## Options Considered

### Two named postures per product, each a structured entry a workspace may override or add to, read by every engine (chosen)

`long-term` and `experimental` ship as structured entries of a registry; a workspace may override either or add its own; one posture is selected per product and read by every engine that works on it.

**Advantages**

- One answer per product to how much care a choice deserves, so sessions converge on it.
- Every shortcut an experiment takes is on record as a debt item, so a rebuild starts from a list rather than a search.
- Products in one group are built as their own aims require: a long-lived product with care, an experiment cheaply.
- An experiment that fails is set down having cost a fraction of a full build; one that succeeds is rebuilt from a record of what was cut.
- Names that state the aim stay true as the trade-offs each allows change.
- A posture written out field by field can be applied by a session that has never seen it, and compared with another before a member chooses.
- A group whose products sit between the shipped postures defines its own, complete in the same fields, without a change to this engine.
- No kernel record kind is needed: a registry already holds a vocabulary and its meanings.

**Disadvantages**

- A product whose workspace defines no posture between the two must pick one of them.
- A registry with a section per posture departs from the plain table most registries hold, and no lint check reads those sections yet.
- An override replaces the shipped entry whole, so a later improvement to the shipped entry does not reach it until someone carries it over.
- A successful experiment carries a maintenance burden until it is rebuilt.
- Recording each shortcut adds a small cost to every experimental change.

### A posture as a line of meaning, shipped postures only

Each posture is a value and one paragraph of meaning in the registry, and only this engine defines postures.

**Advantages**

- Shortest to write and to read.

**Disadvantages**

- A session applying a posture must infer from one paragraph what it allows, where it fits and what it gives up, so two sessions infer differently.
- A group that needs another posture must ask this engine to ship it.

### A posture record kind

Each posture is a record of its own kind, with the fields as front matter or sections, declared by this engine.

**Advantages**

- Lint could check every field of every posture.

**Disadvantages**

- An engine's own kinds load only once the kernel reads an engine's kind declarations, so the kind would wait on that work.
- It adds a kind used by one vocabulary, where a registry already holds vocabularies.

### One posture for the group

**Advantages**

- One setting to choose and maintain.

**Disadvantages**

- Pushes every product the same way, whatever its stage: an experiment is built at the cost of a lasting product, or a lasting product is built with an experiment's shortcuts.

### Postures made of aspects

Each trade-off, such as speed against care, is an aspect set on its own, and a posture is a combination of aspect values.

**Advantages**

- A product could adjust one trade-off without changing posture.

**Disadvantages**

- No aspect has yet been named for products; building them now would be guesswork.

## Consequences

- Intake (`guideline:intake` § One Intake, Whichever Way the Request Arrives, step 4) reads the product's posture.
- A product's records gain `products/{product_slug}/posture.yaml`, and, under `experimental` or any posture that allows what `long-term` does not, one debt backlog item per shortcut taken (`guideline:postures` § Recording Posture Debt).
- `registry:postures` holds a summary table and one section per posture; a workspace that defines postures holds a registry of its own in the same shape, backed by its own Decision.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
