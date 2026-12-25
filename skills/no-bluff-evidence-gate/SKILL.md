---
name: no-bluff-evidence-gate
description: Stop an AI agent (or yourself) from claiming 'done' without mechanical evidence.
---

# No Bluff Evidence Gate

Stop an AI agent (or yourself) from claiming 'done' without mechanical evidence.

## When to use

- Work is delegated to agents or teammates.
- False completion reports have burned you before.

## Workflow

1. Split every 'done' into atomic claims: file created, test passed, post live, payment sent.
2. Attach evidence to each claim: file path with hash, commit id, live URL, screenshot, or log excerpt.
3. For code work, require exit code zero and a non-empty diff; a claim of changed files without a diff is rejected.
4. Verify mechanically where possible: file exists and is non-empty, URL resolves, count matches the ledger.
5. Use an independent judge only for high-risk claims; routine claims pass the mechanical gate.
6. Record undo/rollback before destructive actions. When blocked, report the blocker, never silence or a fake success.

## QA gates

- Evidence checked, not just attached.
- Numbers in the report reconcile with the ledger.
- Failures and partial results stated plainly.

## Common failures

- 'All done' with no links or files.
- Screenshots of drafts presented as live.
- Counts that do not add up.

## Metrics

- False-completion rate, rework caused by bad reports, time from claim to verified.

## Ethics and platform limits

- Never auto-approve your own permission prompts; approval gates belong to the owner.
- Evidence must not leak secrets, tokens, or private data.
