---
name: batch-approval-one-sitting
description: Design scheduled agent work so the owner approves once, in one sitting, instead of all day.
---

# Batch Approval One Sitting

Design scheduled agent work so the owner approves once, in one sitting, instead of all day.

## When to use

- Agents run recurring tasks across platforms.
- Approval prompts interrupt the owner at random hours.

## Workflow

1. Prepare the next day's batch in advance: drafts, visuals, captions, links, and a single review surface.
2. Define approval tiers in writing: routine in-scope actions pre-approved, anything touching login, money, deletion, or settings always manual.
3. Batch-schedule approved items in one sitting; daytime runs execute without new prompts inside the approved scope.
4. Keep a ledger per stream: scheduled, live, held, failed, with links. Routine successes are ledger-only; serious blockers escalate immediately.
5. Consolidate reporting to one fixed time per stream; late reports are a defect, not a style.
6. When a rule changes, propagate it into every live schedule the same day and verify the saved instructions, not just the chat.

## QA gates

- Nothing outside the approved scope runs unattended.
- Stop conditions written: captcha, logout, spam warning, repeated errors.
- Owner can see the queue and its state at any time.

## Common failures

- Approval prompts scattered through the day.
- Schedules still running yesterday's rules.
- Silent failures discovered days later.

## Metrics

- Prompts per day, on-time rate, blocker escalation time, duplicate-post count (target zero).

## Ethics and platform limits

- Pre-approval never covers spending, credential entry, or destructive actions.
- Respect platform pacing; automation must not look like spam.
