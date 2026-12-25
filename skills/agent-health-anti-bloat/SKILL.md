---
name: agent-health-anti-bloat
description: Keep a long-lived AI agent fast and accurate by auditing memory and skill bloat on a schedule.
---

# Agent Health Anti Bloat

Keep a long-lived AI agent fast and accurate by auditing memory and skill bloat on a schedule.

## When to use

- Your agent has accumulated many skills, memories, and rules.
- It feels slower or dumber than when it started.

## Workflow

1. Inventory read-only first: skill count and sizes, duplicate or near-duplicate descriptions, broken frontmatter, memory file size. Change nothing during diagnosis.
2. Set written capacity budgets: maximum core-memory size, maximum skill core size, catalog size that triggers review.
3. Split giant skills into a lean core plus on-demand references with explicit read triggers; move text verbatim, keep pointers in the core.
4. Fix trigger descriptions so skills do not collide; one skill, one clear job.
5. Back up with checksums before any cleanup; one small batch at a time; re-run the health check and compare numbers.
6. Archive rarely used skills only after recording actual usage for a few weeks, never from a guess.

## QA gates

- Diagnosis is read-only; cleanup is a separate approved step.
- Every moved rule remains reachable via a pointer.
- Before/after numbers recorded.

## Common failures

- Installing a third-party 'doctor' that reads secrets or deletes memory.
- Deleting skills from vibes.
- Letting core memory grow unbounded into every session.

## Metrics

- Catalog size, total skill bytes, core memory bytes, duplicate-description count, response latency trend.

## Ethics and platform limits

- Open source is not automatically safe: audit scripts that touch memory, secrets, or approvals.
- Human reviews deletions; the agent proposes, the owner disposes.
