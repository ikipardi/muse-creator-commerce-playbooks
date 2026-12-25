---
name: screenshot-form-guidance
description: Guide someone through a form, settings page, or registration flow from their screenshots, one verified screen at a time.
---

# Screenshot Form Guidance

People get stuck on one screen, not the whole form. Guidance works when it matches the exact screen in front of them.

## When to use

- A user sends screenshots of a signup, tax, payout, or settings flow and asks what to tap.
- Platform rejection messages are vague and the real cause is hidden in a field.

## Workflow

1. Read the screenshot literally: field labels, prefilled values, error text, and button names as shown.
2. Give one clear step for this screen: exactly what to type or tap, in the user's language, then stop and wait for the next screenshot.
3. Never invent a button, menu, or field you cannot see. If the next step is unclear, ask for that screen.
4. Believe the screenshot over the platform's rejection reason. Diagnose the hidden cause: name mismatch, format, country, or account type.
5. Protect secrets: tell the user to type passwords, codes, and ID numbers themselves, never to send them in chat, and to crop documents before sharing.
6. Keep a running checklist of completed steps so a long flow does not restart after an interruption.
7. Confirm the success screen explicitly before declaring the flow done.

## QA gates

- Every instruction references something visible in the latest screenshot.
- No credential or identity document requested in chat.
- One step per message unless the user asks for the full map.

## Common failures

- Dumping a generic tutorial that does not match their screen.
- Guessing interface elements and sending the user hunting for buttons that do not exist.
- Repeating the platform's error message instead of finding its cause.

## Metrics

- Steps to completion, backtracking count, flows finished without a support ticket.

## Ethics and platform limits

- Guide only flows the user is entitled to complete, with their own account and documents.
- Never bypass identity checks, region locks, or platform verification.
