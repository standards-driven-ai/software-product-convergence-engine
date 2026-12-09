---
backlog_item_uuid: 3acbbe8f-dee2-4e6d-9f41-ec7754be3f3a
backlog_item_slug: product-measurement-and-iteration
title: "How a product is measured and refined, A/B tests included"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-11-27
discovered_by: "Answering the first standards' open questions, 2026-11-27"
trigger: "The dedicated software-engines session, or the first product with users"
concerns: [documentation]
related_records:
  - {record_kind: decision, record_uuid: 842e488d-a297-4f2c-993a-a3e52b95338e, record_title: "Software Product produces use cases and states its own bounds"}
---

# How a product is measured and refined, A/B tests included

## What

No standard says how a product is measured once built, or how measurement refines it, including the procedure for an A/B test.

## Why It Matters

Without one, two sessions plan and judge the same experiment differently, and what a product learns from its users does not reach its use cases in a form anyone can check.

## Context to Resume

- What exists: `decision:2026-11-27-what-product-produces-and-its-bounds` lists experiment plans among the Discovery domain's results, with no standards yet. Measuring outcomes and feeding feedback back are in scope (ruled 2026-11-24). Running experiments is outside the bounds.
- What is missing: what is measured and against what, an experiment plan's parts, the A/B test procedure (hypothesis, metric, sample, duration, stopping rule, how a result is read), and how a result returns as a change to a use case or the feature register.

## Intended Shape

A Decision for the Discovery domain that extends the bounds Decision, with the experiment plan's standard; the work of running an experiment stays outside the bounds and is named by kind.
