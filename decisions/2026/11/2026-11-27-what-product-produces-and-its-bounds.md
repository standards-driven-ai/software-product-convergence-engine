---
decision_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e
decision_slug: 2026-11-27-what-product-produces-and-its-bounds
title: "Software Product produces use cases and states its own bounds"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [repository-structure, standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Software Product produces use cases and states its own bounds

## Challenge Statement

This engine has no standards and produces no result kind (`engine.yaml`, `produced_result_kinds: []`), so nothing can be asked of it. Its territory is wider than requirements: it makes the decisions a product manager usually makes (which features a product admits, what it must do, what it costs) and does or assists the research behind them, for several products. Each engine states its own boundaries in its own records and in its manifest's `bounds` field, and engines coordinate only through a steward (the kernel's Decision on its record kinds, § Where kinds live, and its Decision that engines cite only the kernel and the standards they select). The first result kind planned to cross an engine boundary is `use-case`, and a person may supply one. Until this engine says what it produces and where its side of the boundary lies, a request for a use case has no engine to rule it, and work here has no edge to stop at.

## Decision

In its first iteration this engine produces one result kind, `use-case`, following the shared definition at version 0.1.0 and never redefining it; a use case is the basis for building new behaviour, and work that only restores conformance to a standard in force needs none. The engine is one engine with four domains (requirements, scope, discovery, viability), each entering its standards only through a Decision of its own, and it names what lies outside it by the work, never by who does it. What it produces, the domains and their results, and what is outside: `guideline:scope-and-results`.

## Rationale

The engine's territory is a product manager's: deciding what a product admits, what it must do and what it costs, and researching those decisions. That is broader than requirements, which is why the engine is Software Product and why its bounds name four domains rather than one. What is open is which part gets standards first. Requirements is the part a consumer is waiting on, and `use-case` is the only kind planned to cross an engine boundary, so the first standards cover it.

The options differ in how bounds and standards relate. Stating all four domains as inside, while only one has standards, is what lets an overlap check see the whole territory: an engine whose bounds named only requirements would leave scope, discovery and viability open for another engine to claim unnoticed. Holding the other three domains' standards back until a request needs them builds only for a confirmed consumer, and the deferred targets are recorded rather than lost. Writing every domain's standards first would close that gap, but it would build ahead of any request and could not fit the launch window. Splitting the territory into several engines would make each narrower, but admission, the order of admitted features and the use case share one ratifying role and one chain of consumers, and the engine that decides admission already holds the evidence another engine would have to be handed. Leaving the engine out of the first iteration would cost less before launch, but work done without it would be redone, and decisions made meanwhile would be recorded twice.

Naming outside work by kind rather than by engine keeps this record true whichever engines a group installs. Answering customers may fall to a customer-success discipline and audits to a compliance one, and contacting people outside the group belongs to many disciplines for many purposes, so no single owner could be named truthfully. None of this work needs to be a person's.

Upkeep (technical debt, security, dependencies) is not this engine's to rule, and a security fix must not wait on a use case. What this engine does hold for upkeep is a share of a product's capacity: when planned work exceeds the budget to take it on, the scope domain sets allowances within the product, such as standing capacity for debt, and circumstances shift them (a major security issue preempts the rest). For a small project the question does not arise.

**When to revisit:** when another domain gets its first standard (that Decision extends this one); when the kernel's `bounds` field is designed and its overlap test needs a different shape; when a split trigger fires: agents rather than a person are to contact research participants, a role other than the one that admits features begins confirming use cases, or the first product that is not software arrives.

## Options Considered

### Produce `use-case` first; state all four domains as inside the bounds (chosen)

One engine holds requirements, scope, discovery and viability. Only requirements has standards in the first iteration; the other three are stated as inside the bounds and get standards through their own Decisions.

**Advantages**

- Gives the waiting consumer its kind at once.
- The stated bounds match the engine's whole territory, so an overlap check sees all of it and no other engine can claim scope, discovery or viability work unnoticed.
- Builds standards only for a confirmed consumer; the deferred domains keep their recorded targets.
- Admission, ranking and the use case stay with the one role that ratifies them and with the evidence behind them.

**Disadvantages**

- Three domains are inside the bounds with no standards; a request in them has nothing to follow yet.

### State bounds only for what has standards

The bounds grow with the standards: requirements now, each other domain when its first standard is signed.

**Advantages**

- Bounds and standards always agree.

**Disadvantages**

- Another engine's stated bounds could claim scope, discovery or viability work that belongs here, and the overlap check would not catch it.
- The engine would read as narrower than its territory, so a boundary check would route that work elsewhere or nowhere.

### Write standards for all four domains before release

**Advantages**

- Nothing inside the bounds lacks a standard.

**Disadvantages**

- Builds standards before any request needs them.
- The launch window (goal 2026-12-03, deadline 2026-12-09) does not hold them.

### Split the territory into several engines

For example, a requirements engine, a research engine and a commercial engine.

**Advantages**

- Each engine is narrower, and its standards smaller.
- Research done in its own engine is independent of the decision it informs.

**Disadvantages**

- Admission, the order of admitted features and the use case share one ratifying role and one chain of consumers; splitting them adds handoffs without separating any real difference.
- The engine that decides admission already holds the evidence; another engine would have to be handed it, with loss.
- Independent research can be had inside one engine by running it in blind sessions.

### Leave Software Product out of the first iteration

Start with requirements only, written by hand, and bring this engine online later.

**Advantages**

- Less to build before launch.

**Disadvantages**

- Work done in the meantime would be done without the engine and redone once it exists.
- Decisions made meanwhile would be recorded once by hand and again when the engine arrives.

## Consequences

- A request for a `use-case` can be routed here once this Decision is signed and the manifest lists the kind.
- Each further domain is added by a Decision that extends this one.
- Whether the first iteration's minimum must also include the scope domain before launch is open: `backlog/first-iteration-scope-minimum.md`.
- Upkeep's basis is ruled for every engine that builds software. Acting on intent is foundational to every engine, not only this one; what remains open is `backlog/confirmed-intent-generalization.md`.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
