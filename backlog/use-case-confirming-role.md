---
backlog_item_uuid: 89c54bdf-4f6b-4651-b449-7099dc542c98
backlog_item_slug: use-case-confirming-role
title: "How the role that confirms a use case is shipped"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Writing the engine's first standards, 2026-11-27"
trigger: "Before the first use case is confirmed by anyone other than the maintainer"
concerns: [session-conduct]
related_records:
  - {record_kind: decision, record_uuid: 2aac574d-ee86-4897-85de-34d5f24deb09, record_title: "Software Product takes in a member's intent, through a steward or directly"}
---

# How the role that confirms a use case is shipped

## What

The 2026-11-24 ruling names the product owner as the role that admits features, confirms use cases and accepts what was built. The kernel's ratifier roles hold only `standards-maintainer`, which signs standards and Decisions, not results.

## Why It Matters

`decision:2026-11-27-product-takes-in-a-members-intent` puts a use case in force only once confirmed; until the role is shipped, only the maintainer can confirm one.

## Context to Resume

- Settled 2026-11-27: the default role is `product-manager`. Open: how it is shipped (a role bundle or a kernel capability).
- Ratifier roles are configurable; a group or package may add them (the kernel's ratifier-roles registry).
- The kernel's grant work (ratification backed by a member's grant of a capability) may express confirmation as a capability rather than a role; each engine may ship optional simple roles (ruled 2026-11-27).
- A split trigger is recorded: if different roles sign use cases and gate outcomes, requirements may part from scope.

## Intended Shape

Either a `product-manager` role this engine ships in its optional role bundle, with the capability to confirm a use case, or a kernel capability every result kind uses; decided with the grants work.
