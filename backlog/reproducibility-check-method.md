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
trigger: "The next use cases written under these standards with the full battery run over them; the first trigger fired on 2026-12-09"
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
- **The trigger fired on 2026-12-09**, when the first use cases were written under these standards: five use cases for a small product, written in a workspace by a routed session. Tokens per run, as the agents reported them in their hand-backs (self-reported, not independently measured), covering all five use cases together:

  | Run | Model | Tokens |
  | --- | --- | --- |
  | Blind reader A (this check) | Haiku | about 82k |
  | Blind reader B (this check) | Sonnet | about 77k |
  | Closed-question form checks (not this check) | Sonnet | about 63k |
  | Closed-question source checks (not this check) | Sonnet | about 91k |

  So this check cost about 159k tokens for five use cases, roughly 32k per use case, against about 154k for the closed-question checks beside it. Fresh and cached tokens were not separated, time was not recorded, and the rest of the battery was not run, because the kernel's review battery cannot yet run over results kept in a workspace (recorded here as `backlog:check-product-records-where-they-live`; a kernel gap this measurement depends on), so this check's share of a full run is unknown.
- **Differences the two readers surfaced, each fixed in the use case:** which error is reported first when several apply (two use cases); how a special case affects a sequence rule; which values an ordering step reads; whether a correction recomputes a derived value; recording the same value twice; and an unstated hint that names are unique. Each was settled by rewording the use case; none was traced to a reader's model. The readers otherwise agreed.
- Running the battery in chunks, one use case at a time, is a post-launch optimization, not part of this item.
- Open: what happens when rounds of `pattern:independent-reader-reproducibility` never reach agreement, for example a difference that comes from a reader's model rather than the text; one option is to put the difference to the member.
- **Defined target:** a cost per use case for this check and for the full battery, with fresh and cached tokens and time kept apart, measured over at least the next few use cases; every difference recorded with its cause (the text, or a reader's model); and a ruling from the maintainer on whether the cost is acceptable, or which change to make (cheaper readers, chunked runs, or running the check only on changed parts).
- **Known gap meanwhile:** the check runs on every use case at its current cost; the one measurement above is the only evidence, and it does not cover the full battery. The full battery, which a use case must pass before it is put to the member (`guideline:use-cases` § The Checks), was not run on those five use cases.

## Intended Shape

The measurements above extended to the full battery and to more use cases, reported to the maintainer with a recommendation, and the maintainer's ruling placed in `guideline:use-cases` § The Checks, backed by a new Decision that revises `decision:2026-11-27-a-use-case-is-precise-enough-to-reproduce-its-behaviour`.
