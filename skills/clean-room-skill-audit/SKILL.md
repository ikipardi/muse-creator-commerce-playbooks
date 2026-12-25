---
name: clean-room-skill-audit
description: Audit a found AI-agent skill or tool before adopting it, then rebuild only the safe pattern in your own words.
---

# Clean-Room Skill Audit

Found skills spread fast and carry hidden costs. Audit first, adopt the pattern, never install the package blind.

## When to use

- Someone shares a skill, prompt pack, or agent tool you want to reuse.
- You maintain your own skill library and must keep it safe and original.

## Workflow

1. Read the license first. No license means no reuse rights, however public the code looks.
2. Inventory what it touches: scripts, installers, network calls, credentials, cookies, personal data, paid services, and sponsor funnels.
3. Separate pattern from payload. The workflow idea may be sound while the scripts, assets, and upsells are not.
4. Reject on sight: auto-approval of permission prompts, credential or cookie collection, captcha or anti-detection bypass, wallet or trading execution, and anything that writes memory or identity files without review.
5. Rewrite the surviving pattern from scratch in your own words and code. Do not copy text, assets, or examples.
6. Record the verdict per source: adopted pattern, rejected parts, license, and date checked.
7. Test the rebuilt skill on one small real task before trusting it in a schedule.

## QA gates

- License named and compatible with how you will publish.
- Zero upstream scripts executed during the audit.
- Rebuilt skill contains no upstream text, branding, or referral links.

## Common failures

- Treating a repository license as covering third-party assets inside it.
- Installing first and reading later because the demo looked impressive.
- Importing a whole pack and bloating the agent context with skills never used.

## Metrics

- Sources audited, adopted versus rejected ratio, incidents avoided, skills actually reused within 30 days.

## Ethics and platform limits

- Credit the inspiration where appropriate; never claim the upstream work as yours.
- If rights are unclear, the pattern stays private or is dropped.
