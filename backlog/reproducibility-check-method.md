---
backlog_item_uuid: f32b0e92-688e-47f3-a905-a9390193ef09
backlog_item_slug: reproducibility-check-method
title: "What the reproducibility check on a use case costs"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Writing the engine's first standards, 2026-11-27"
trigger: "ready"
concerns: [guardrails]
related_records:
  - {record_kind: decision, record_uuid: 03346ff4-10f3-4a9b-b03b-c08e5ad6aba9, record_title: "A use case is precise enough that independent readers derive the same behaviour"}
---

# What the reproducibility check on a use case costs

## What

`decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour` checks reproducibility by two blind restatements of the use case, as one part of the full guardrail battery. When it runs and on which readers are ruled (2026-11-27); what remains open is what it costs and what it misses.

## Why It Matters

Too costly and the engine is slower than writing by hand; misses that are never counted cannot be fixed.

## Context to Resume

- Ruled 2026-11-27: the full battery, this check included, runs on every result once this engine completes its portion of a request and before its branch merges to the request branch. The readers are Haiku and Sonnet, per the kernel's explain-back guardrail.
- Measurement that costs tokens or time is an advanced opt-in; this engine has opted in (2026-11-26).
- **Ready, with no trigger** (the maintainer's ruling of 2026-12-15, in steward request `01a27cc1-6a21-72aa-b14b-cdf3a0253245`): a trigger that has fired, and does not depend on later or repeated occurrences, is not kept. The rule is routed to the kernel as a Decision, proposed in its pull request 16, "Kernel follow-ups: battery run rules, template guidance in engine-migrate, grant capability check, backlog", https://github.com/standards-driven-ai/convergence-engine-kernel/pull/16, an open draft when read on 2026-12-15.
- **What a measurement must separate:** this check's two readers each read the whole use case, so its cost grows with the length of the use case and sits beside the closed-question checks, which read the same use case again. A measurement reports this check's share apart from theirs, and fresh tokens apart from cached ones.
- **Kinds of difference two readers can surface:** which error is reported first when several apply; how a special case affects a sequence rule; which values an ordering step reads; whether a correction recomputes a derived value; a value recorded twice; an unstated assumption, such as that names are unique. Each is fixed by rewording the use case (`pattern:independent-reader-reproducibility` § Shape, steps 4 and 5); whether a difference that comes from a reader's model can be is open (below).
- The full battery cannot yet run over results kept in a workspace (`backlog:check-product-records-where-they-live`; a kernel gap), so a measurement of the full battery waits on it.
- Running the battery in chunks, one use case at a time, is a post-launch optimization, not part of this item.
- Open: what happens when rounds of `pattern:independent-reader-reproducibility` never reach agreement, for example a difference that comes from a reader's model rather than the text; one option is to put the difference to the member.
- **Defined target:** a cost per use case for this check and for the full battery, with fresh and cached tokens and time kept apart, measured over several use cases; every difference recorded with its cause (the text, or a reader's model); and a ruling from the maintainer on whether the cost is acceptable, or which change to make (cheaper readers, chunked runs, or running the check only on changed parts).
- **Known gap meanwhile:** the check runs on every use case at a cost no one has measured independently, and the full battery, which a use case must pass before it is put to the member (`guideline:use-cases` § The Checks), cannot yet run where use cases live.

## Intended Shape

Measurements of this check and of the full battery over several use cases, reported to the maintainer with a recommendation, and the maintainer's ruling placed in `guideline:use-cases` § The Checks, backed by a new Decision that revises `decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour`.
