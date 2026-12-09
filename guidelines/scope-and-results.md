---
guideline_uuid: 0df26340-3e9a-44e2-8299-3d52d266db80
guideline_slug: scope-and-results
title: "What Product Produces and Its Bounds"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
  - {record_kind: decision, record_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e, record_title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"}
---

# What Product Produces and Its Bounds

What this engine produces, which work needs it, and where its side of each boundary lies. Read it before taking on a request, to tell whether it belongs here. Why: `decision:2026-11-27-what-product-produces-and-its-bounds`.

## What It Produces

1. **In its first iteration this engine produces one result kind: `use-case`.** The kind's definition (its parts, checks and versions) is a shared module in the standards repository, at version 0.1.0 (`standard-modules/result-kind/use-case/definition.md` in `convergence-engine-standards`); this engine follows that version and never redefines the kind. Until the module is released and this engine selects it, it is cited by path and version: `backlog/pin-the-use-case-definition.md`.
2. How this engine takes in a request is `guideline:intake`; how it writes and checks a use case is `guideline:use-cases`.
3. **A use case is the basis for building new behaviour:** anything that changes what users can do. Work that only brings something back into line with a standard already in force (a vulnerable dependency updated, drifted code restored) needs no use case and does not pass through this engine.

## What Is Inside

One engine with four domains. Each enters this engine's standards only through a Decision of its own.

| Domain | Results | Standards today |
| --- | --- | --- |
| Requirements | `use-case`, with acceptance criteria and quality requirements; acceptance of what was built | `guideline:intake`, `guideline:use-cases` and this guideline |
| Scope | The product definition with admission criteria; the feature register; positioning; the product's name; allowances within a product | None yet |
| Discovery | Findings; opportunities; experiment plans | None yet |
| Viability | The price list with plan tiers; the investment case | None yet |

Done in place, never results: clarifying a request, research for one decision, and sorting feedback into stated problems. Several products are kept apart by directory, `products/{product_slug}/`.

## What Is Outside

Named by the work, never by who does it:

- goals, efforts, order across products, and the decision to fund (the group's; a product's own targets, run-cost ceiling, load and time to first version are this engine's, `guideline:product-targets`);
- technical design, user-experience design, feasibility, and work under design or implementation standards;
- rollout, feature flags, running experiments, and acting on price;
- announcements and other words for readers outside the group;
- contacting people outside the group, answering customers, and audits.

`engine.yaml`'s `produced_result_kinds` declares it. Its `bounds` join it once the kernel's manifest allows the field (`decision:2026-11-26-engines-cite-only-the-kernel-and-selected-standards` § Consequences in the kernel; `backlog:declare-bounds-in-the-engine-manifest`).
