---
name: stream-highlights-engine
description: Multi-stage pipeline for turning raw livestream logs, transcripts, and chat spikes into ranked short-form clips and long-form VOD chapters. Use when planning edits from multi-hour broadcasts.
---

# Stream Highlights Engine

## Scope & Boundaries
- Works from timestamps, transcripts, chat logs, or manual markers.
- Does not invent quotes, speakers, or verified events missing from the input.
- Separates **standalone shorts** (30–60s), **mid-form edits** (2–5m), and **VOD chapters**.

## Required & Optional Inputs
- **Required:** broadcast duration, at least one candidate timestamp/marker or transcript excerpt, target platforms.
- **Optional:** monetization/sponsor constraints, recurring series format, B-roll/overlay library notes.
- If exact timestamps are missing, mark candidates as `UNVERIFIED_TIME` and list what log export is needed.

## Pipeline
1. **Segmentation:** Group adjacent markers into candidate arcs (`setup -> tension -> payoff`). Merge duplicates within 45 seconds unless they represent distinct jokes.
2. **Context Audit:** Check whether a viewer with zero prior stream knowledge understands the joke/argument in < 5 seconds.
   - `SELF_CONTAINED`: ready for Shorts/Reels/TikTok.
   - `NEEDS_COLD_OPEN`: requires a 1-line text card or 3-second recap.
   - `VOD_ONLY`: keep in long-form compilation or chapter list.
3. **Scoring (0–100):**
   - Hook strength (0–30): novelty, contrast, stakes, or immediate question.
   - Payoff density (0–25): ratio of dead air to punchlines/insights.
   - Retention & rewatchability (0–25): open loops, callbacks, visual change.
   - Policy & clearance risk (0–20, inverted): music rights, DMCA/TOS flags, sponsor conflicts.
4. **Packaging:** Generate 3 hook variants per top clip (curiosity gap, contrarian claim, outcome-first) and note exact cut points (pre-roll buffer, hard out).

## Output Contract
- **Executive Summary:** total candidates, top picks by format, biggest context/rights blockers.
- **Ranked Queue (Markdown Table):** `Rank | Time Range | Format | Score | Context Tag | Hook Draft | Editor Notes`.
- **Long-Form Chapter Map:** chronological timestamps with descriptive, non-clickbait titles.
- **Review Checklist:** verify copyright/audio, check facecam crop safety, confirm sponsor exclusions.
