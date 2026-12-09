---
registry_uuid: 7486671a-5f2c-460a-aea1-740cb7003ea1
registry_slug: postures
title: "Product Postures"
record_schema_version: 1
standing: active
---

# Product Postures

The postures this engine ships, which set how much care, time and cost the work on a product takes; each is defined in the shape `pattern:posture-entry` gives, and a workspace may override one or add its own (`guideline:postures` § Overriding and Adding Postures). Why: `decision:2026-12-06-each-product-selects-a-posture`.

| Value | Name | Goal |
| --- | --- | --- |
| `long-term` | Long-term | Build a product that succeeds over years: scalable, available, durable and maintainable. |
| `experimental` | Experimental | Learn quickly, at a fraction of the cost, whether an unproven idea is worth investing in, such as whether a product has market fit. |

## `long-term`

- **Name:** Long-term
- **Goal:** Build a product that succeeds over years: scalable, available, durable and maintainable.
- **Rationale:** Foundations laid with care take longer and cost more at first, and repay it over the product's life. A product meant to last that is built on shortcuts pays for each one later, when it is harder to change and more depends on it.
- **What it does:**
  - Lays foundations with care, designing for scale, availability and durability from the start.
  - Researches an idea that is not common industry knowledge, or proves it by experiment, before building a solution on it.
  - Prefers more robust patterns and a more robust stack, even where they take longer and cost more at first.
- **What it does not do:**
  - Take a shortcut that saves time or money now and must be undone later.
  - Build on an unproven idea without research or an experiment behind it.
  - Choose a stack known not to last.
- **Advantages:**
  - The product grows without being rebuilt, and its maintenance stays predictable.
  - What it costs over its life is lower, since nothing built is built twice.
- **Disadvantages:**
  - The first release comes later and costs more.
  - If the idea turns out to have no value, the care spent on scale and durability is lost.
- **Excels in:**
  - A product whose value is established: a known demand, a committed customer, a replacement for a system in use.
  - A product that holds data or obligations others rely on.
  - Work expected to last for years.
- **Suboptimal for:**
  - Testing whether an unproven idea has value.
  - A demonstration, a prototype, or anything likely to be set down within months.

## `experimental`

- **Name:** Experimental
- **Goal:** Learn quickly, at a fraction of the cost, whether an unproven idea is worth investing in, such as whether a product has market fit.
- **Rationale:** Most of what a lasting build pays for is lost if the idea fails. An experiment that fails is set down having cost little; one that succeeds carries a maintenance burden briefly while it is rebuilt from a record of what was cut.
- **What it does:**
  - Moves fast, taking trade-offs `long-term` never allows where they buy that speed or saving: a stack known not to last, maintenance challenges expected within weeks to months, no scaling, limited availability.
  - Records every shortcut as posture debt in the change that takes it (`guideline:postures` § Recording Posture Debt).
- **What it does not do:**
  - Take a trade-off for its own sake, one that buys no speed or saving.
  - Loosen a rule an engine's standards hold in every posture.
  - Leave a shortcut unrecorded.
- **Advantages:**
  - An answer on the idea's value at a fraction of a full build's cost.
  - Little is lost when the idea fails, and a successful one is rebuilt from a list rather than a search.
- **Disadvantages:**
  - A successful experiment carries a maintenance burden until it is rebuilt.
  - Recording each shortcut adds a small cost to every change.
  - Whoever uses the experiment meets its limits: no scaling, limited availability.
- **Excels in:**
  - Testing market fit, or any idea whose value is unknown.
  - Prototypes and proofs of concept.
- **Suboptimal for:**
  - A product that holds data or obligations others rely on over time.
  - Work whose value is already established, or that must scale and stay available from its first day.
