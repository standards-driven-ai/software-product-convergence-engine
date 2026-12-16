---
backlog_item_uuid: 4893012b-95d9-4f27-9ea8-11df8b0e90c4
backlog_item_slug: source-types-beyond-request-supplied-result-and-ruling
title: "Source types for a brief, a scope document in another repository and an outside regulation"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-09
discovered_by: "A use-case session routed by a steward, 2026-12-09"
trigger: "The kernel's source records define their forms, or the next use case cites a source none of the three types fits"
concerns: [sourcing, vocabulary]
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# Source types for a brief, a scope document in another repository and an outside regulation

## What

The `use-case` definition, version 0.1.0 (the version `guideline:use-cases` § The Definition It Conforms To cites), allows three source types: `request`, `supplied-result` and `ruling` (its § Sources; lint `USE_CASE_SOURCES`). The first use cases written under it cited three sources that fit none of them cleanly:

- **A brief:** a product brief of suggestions and preferences, not a request for one use case and not a ruling.
- **A settled-scope document in another repository:** a list of what is known and what is open, kept by the product's owners outside the workspace.
- **An outside regulation:** a published rule set from an external body that the product must follow.

The session typed the brief as a `request` and the other two as `ruling`.

## Why It Matters

A wrong type misstates how far a source may be relied on: a regulation is not a ruling of the member's, and a brief's suggestions are not a request the member made. Sessions also type the same kind of source differently, so the check cannot tell a misused source from a mistyped one.

## Context to Resume

- **The vocabulary's owner:** the source types are the `use-case` result-kind module's, in `convergence-engine-standards`; a change to them is made there, behind a Decision, and this engine cites the definition as `guideline:use-cases` § The Definition It Conforms To says (by path and version until `backlog:pin-the-use-case-definition` pins it). The change is routed there as its backlog item `use-case-source-types-for-briefs-scope-documents-and-regulations` (`backlog/use-case-source-types-for-briefs-scope-documents-and-regulations.md` in `convergence-engine-standards`, proposed in its pull request 9, "Record two gaps routed from the Software Product and Software Design engines", standards-driven-ai, https://github.com/standards-driven-ai/convergence-engine-standards/pull/9, an open draft when read on 2026-12-15; cite it at the merged commit once that request merges (the kernel's `guideline:versioning` § Citations, rule 2)); this item tracks the dependency.
- **Depends on the kernel's source records** (`backlog:source-records` in `convergence-engine-kernel`): its `source_form` vocabulary says what a source is as stored (for example `received-document`, `working-document`). The use-case source type says what role the source plays for the use case. The two should be defined together so neither restates the other.
- **Defined target:** the source types cover at least a brief or other member-supplied guidance, a document of settled scope held elsewhere, and an external regulation or standard, each with what it is and is not, how far a statement may rest on it, its locator forms, and an invented example; or a ruling that these fit an existing type, with the rule for telling them apart written into the definition.
- **Known gap meanwhile:** such a source cannot be typed correctly. A statement that rests only on it is not settled by a request, a supplied result or a ruling, so it becomes an open question for the member (`guideline:intake` § No Requirement Is Invented); where a session must type the source to proceed, it records the choice as an Assumption (the kernel's `guideline:assumptions-objections-and-waivers` § Assumptions). The first use cases instead typed such sources as the nearest type, which this item does not endorse.

## Intended Shape

A revision of the `use-case` definition's § Sources, with its Decision, cited by this engine's `guideline:use-cases` at the version it pins.
