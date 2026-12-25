---
name: multi-platform-content-queue
description: Run scheduled content across several platforms as one paced queue with a verified ledger and no duplicates.
---

# Multi-Platform Content Queue

Several streams, one operator, one agent: the queue is the product. Pacing and proof keep accounts alive.

## When to use

- You publish on three or more platforms on a recurring schedule.
- Missed slots, duplicates, or spam warnings have already bitten you.

## Workflow

1. Give every stream a fixed slot pattern with hard daily caps. Never double up to catch up after a miss.
2. Prepare the next batch before the approval sitting, so the owner approves once instead of being interrupted all day.
3. Keep one ledger per stream: slot, topic, format, published time, live link, asset source, and errors.
4. Check the ledger and the platform itself before publishing; duplicates usually come from trusting memory.
5. Publish manually or through official routes at human pace, with varied pauses between actions.
6. Verify each item live after publishing and record the link before claiming the slot done.
7. Stop the stream for the day on the first captcha, spam warning, or logout, and report the blocker instead of pushing through.

## QA gates

- Ledger count reconciles with live posts for the day.
- No two slots share topic, visual, and caption.
- Every published item has a recorded live link.

## Common failures

- Scheduling everything at once and looking like a bot burst.
- Retrying a failed slot until the platform flags the account.
- Reporting success from the composer screen without checking the live post.

## Metrics

- Slots published on time, duplicates, warnings, reach per slot, approval interruptions per day.

## Ethics and platform limits

- Respect each platform's automation rules; official scheduling and manual publishing beat disguised automation.
- Caps protect the account; growth bought with spam behavior is borrowed.
