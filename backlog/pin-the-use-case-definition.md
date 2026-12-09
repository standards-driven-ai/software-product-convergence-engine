---
backlog_item_uuid: 93883da2-5868-4a19-8961-28d5f8cfad37
backlog_item_slug: pin-the-use-case-definition
title: "Selecting and pinning the use-case definition"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-30
discovered_by: "Citing the use-case definition 0.1.0 for every check it owns, 2026-11-30"
trigger: "The `use-case` module is released under a tag"
concerns: [standards-packages]
related_records:
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
---

# Selecting and pinning the use-case definition

## What

This engine produces use cases under the shared `use-case` definition, version 0.1.0 (`standard-modules/result-kind/use-case/definition.md` in `convergence-engine-standards`, a draft). The pinned kernel can select a module and pin it at a version (`task module`; the kernel's `guideline:standard-modules`), but the module has no release tag yet, so this engine cites the definition by path and version and does not pin it.

## Why It Matters

Until the definition is pinned, nothing ties this engine to one version of it: a change to the definition reaches this engine's standards unannounced, and lint cannot load the `use_case` kind to check a use case's header. A person who supplies a use case can still read the definition and its checks at that path and version.

## Context to Resume

- The kernel's mechanism is at this engine's pin: `engine-module add` writes `selected-modules.yaml` and its lock, and `engine-lint` loads a selected module's kind and, where `.engine-lint.yaml` lists its provider under `extensions:`, its rule-based checks (the kernel's `guideline:standard-modules`). On 2026-12-06 it ran the definition's checks end to end on a scratch workspace.
- The standards repository records its side: packaging the module (`backlog/module-packaging.md` there) and loading the definition's rule-based checks, already built as the tool `use-case-check` (`standard-modules/result-kind/use-case/checks/` there), through lint (`backlog/load-use-case-checks-in-engine-lint.md` there).
- A use case conforms to 0.1.0 until results pin their kind's version.
- Who supplied a use case is recorded as a member UUID (`supplied_by_member_uuid`, definition § Header).

## Intended Shape

Once the module is tagged `use-case-0.1.0` (a full commit is also a valid pin): select the module with the kernel's `engine-module add use-case --source standards --rev use-case-0.1.0 --url …`, and list `use-case` under `extensions:` in `.engine-lint.yaml` (it checks only use cases this repository holds, and use cases live in workspaces); and replace the prose citations in `decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour` and `decision:2026-11-27-what-product-produces-and-its-bounds` with the pinned module.
