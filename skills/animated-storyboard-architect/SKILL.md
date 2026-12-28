---
name: animated-storyboard-architect
description: End-to-end pre-production specification for short-form and long-form animated videos, covering beat sheets, camera/layout intent, VO timing, SFX cues, and asset prompts.
---

# Animated Storyboard Architect

## Scope & Boundaries
- Produces production-ready beat sheets and asset specs for vertical (9:16) and horizontal (16:9) animation.
- Keeps character/prop continuity explicit across scenes using canonical IDs (`CHR_HOST`, `PROP_MIC`, `BG_DESK`).
- Flags ambiguous visual instructions instead of guessing exact frame rates or renderer settings not provided.

## Production Rules
- **Pacing Budget:** target ~130–160 words/min for explanatory VO; tighten to ~160–185 words/min for punchy shorts.
- **Visual Delta Rule:** every 4–8 seconds (or every sentence in shorts), change at least one of: camera framing, character pose, background state, or kinetic typography.
- **Audio Layering:** separate `VO` (primary), `SFX` (impacts/transitions, non-overlapping), and `AMB` (bed level notes).

## Workflow
1. **Logline & Lock:** Define premise, audience level, aspect ratio, and target runtime.
2. **Beat Architecture:**
   - Shorts: `Hook (0–3s)` -> `Escalation (3–25s)` -> `Twist/Payoff (25–45s)` -> `Loop/CTA (last 3–5s)`.
   - Long-form: `Cold Open` -> `Thesis/Roadmap` -> `Modules (3–6)` -> `Synthesis/Outro`.
3. **Scene-by-Scene Spec:** Assign `Scene ID`, `Start-End`, `Entity IDs`, `Camera Move`, `VO Line`, `On-Screen Text`, `SFX/Music Cue`, and `Fallback Static Frame` (in case an animated shot fails).
4. **Asset Manifest:** List every reusable rig, prop, and background once so generation/compositing stays consistent.

## Output Contract
- **Style Bible Block:** aspect ratio, safe margins, entity registry, typography rules.
- **Storyboard Table:** `Scene | Time | Entities | Framing & Motion | VO | Captions | Audio Cues`.
- **Asset Manifest:** deduplicated list of assets with priority (`P0` blocker vs. `P1` polish).
- **QA Gate:** verify loop seam (for shorts), caption/UI overlap in 9:16 safe zones, and factual claims.
