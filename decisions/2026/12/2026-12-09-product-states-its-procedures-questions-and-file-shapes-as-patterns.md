---
decision_uuid: e919effd-797b-41c8-b4a7-2ab87259d1ae
decision_slug: 2026-12-09-product-states-its-procedures-questions-and-file-shapes-as-patterns
title: "Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [guardrails, documentation]
decision_form: directive
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T11:05:00Z"}
related_records:
  - {record_kind: decision, record_uuid: e8b49ab0-e6d1-4480-8afb-fdbc282bdd3f, record_title: "A pattern states a shape to apply, and a guideline guides how to choose"}
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
  - {record_kind: decision, record_uuid: ace8b602-fae0-46c6-ba27-c956d969cc12, record_title: "Each product selects a posture; two ship, and a workspace may override them or add its own"}
  - {record_kind: decision, record_uuid: 9159523c-612e-45af-bf24-a5b80f2ba06e, record_title: "A product states its own targets, run-cost ceiling, load and time to first version beside its posture"}
---

# Software Product states its procedures, questions and file shapes as patterns, checked where a guardrail can reach them

## Challenge Statement

This engine's guidelines held steps a session carries out (taking in a request, checking a use case by two readers), questions it puts to a member (the intent behind a use case, a product's targets) and the shape of a file (a product's posture file, a posture debt item) inside guidance. The kernel's `decision:2026-12-08-a-pattern-states-a-shape-and-a-guideline-guides-a-choice` makes each of these a pattern of its own type, but leaves to each engine which of its sections to move, how far guardrails check them, and what happens to a gap no check can yet reach. Left as guidance, a step list or a field list is read as advice and applied unevenly by two sessions; the intent questions in particular were stated nowhere, so each session chose its own.

## Decision

The maintainer directed, for this engine:

- **Patterns first, guidelines kept thin.** Every section of a guideline that is a procedure, a question set or a shape moves to a pattern of that type, and the guideline keeps only how to choose and why, citing the pattern. In this engine that is `pattern:request-intake`, `pattern:use-case-intent-questions`, `pattern:product-posture-file`, `pattern:posture-debt-item`, `pattern:product-targets-questions` and `pattern:independent-reader-reproducibility`; `guideline:scope-and-results` stays a guideline.
- **A question set states its questions in full.** `pattern:use-case-intent-questions` draws out one question for each part of the `use-case` definition that a member's answer fills (`guideline:use-cases` § The Definition It Conforms To), with the follow-up for an answer that does not fill it.
- **A guardrail covers the patterns wherever a check can read an instance.** `guardrail:product-pattern-conformance` asks each changed instance its pattern's Conformance Question, and the kernel's `guardrail:standard-form` runs over this engine's guidelines and patterns.
- **Every gap is tracked.** A pattern no guardrail can yet check, and a move this engine cannot make alone, is a backlog item stating its target, its trigger and the gap meanwhile.

## Rationale

A shape stated as a shape is applied the same way by every session, and a guardrail can ask whether an instance follows it; the same content inside guidance is weighed, and two sessions weigh it differently. Splitting only what is a procedure, a question set or a shape keeps the judgement where it is judged. Covering a pattern only where an instance can be read, and recording the rest, keeps a check from claiming coverage it cannot give.

**When to revisit:** when a workspace can select this engine's guardrails, or the kernel gains a guardrail that asks any pattern's Conformance Question; when a request record makes the asking checkable.

## Options Considered

No alternative was weighed: this Decision records a directive.

## Consequences

- `guideline:intake`, `guideline:postures`, `guideline:product-targets` and `guideline:use-cases` cite the new patterns and keep only guidance.
- `.engine-review.yaml` puts `patterns/**` on the records surface and selects `guardrail:standard-form` and `guardrail:product-pattern-conformance`; `.engine-lint.yaml` governs `guardrails/`.
- The gaps are `backlog:check-product-records-where-they-live`, `backlog:check-the-asking-once-it-is-recorded`, `backlog:share-the-independent-reader-check`, `backlog:share-the-intake-skeleton` and `backlog:share-the-targets-questions-with-design`.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
