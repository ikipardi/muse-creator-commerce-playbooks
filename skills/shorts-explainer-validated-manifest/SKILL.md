---
name: shorts-explainer-validated-manifest
description: Produce a 30-45 second explainer Short from a validated episode manifest before rendering.
---

# Shorts Explainer Validated Manifest

Produce a 30-45 second explainer Short from a validated episode manifest before rendering.

## When to use

- You make short vertical explainers.
- Rights and captions keep causing rework.

## Workflow

1. Write the script first: hook in two seconds, one idea, closing question. Roughly 80-95 words for 35 seconds in most languages; time it by reading aloud.
2. Record your own voice or use a voice you have written permission for. Voice cloning without consent is out, whatever the tool allows.
3. Build a manifest: scenes, durations, caption screens of at most seven words with word timings, every asset with its license, voice permission, aspect ratio, loudness target.
4. Validate the manifest mechanically before rendering: reject missing licenses, overlapping captions, text overflow, wrong ratio or loudness range.
5. Render deterministically from code or templates you own; burn captions inside the safe area, avoiding platform buttons.
6. QC extracted frames: text not clipped, contrast sufficient, visuals match narration. Normalize loudness and measure it, do not eyeball it.

## QA gates

- Every asset licensed or self-made; music original or licensed.
- AI content labeled where the platform requires.
- Final file probed: resolution, fps, duration, audio.

## Common failures

- Rendering first and discovering rights problems after.
- Caption walls nobody can read on a phone.
- Cloned voices and borrowed clips.

## Metrics

- Retention at hook, average view duration, comments answering the closing question, production time per episode.

## Ethics and platform limits

- No reuploading others' clips as 'explainer' content.
- Disclose sponsorships and affiliate links in the video and description.
