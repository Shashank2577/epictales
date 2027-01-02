# Epictales v2 — Production Bible

A scene-accurate production reference built **only** from the five @epicsanatantales reference reels Alex supplied, as inspected on 2027-01-01, plus their captions. Nothing from any earlier rejected work is used, copied or referenced.

## Sources
- https://www.instagram.com/reel/DhK5oobukyQ/ — Kishkindha Kand | 4K Version | The Kingdom of the Vanaras (2026-12-20)
- https://www.instagram.com/reel/DhN9C6uBAoO/ — UNINSPECTED — age-restricted, title unknown (unknown)
- https://www.instagram.com/reel/DhTGoNZBSLK/ — Lanka | Part 3 | Inside Ravana's Golden Kingdom (2026-12-23)
- https://www.instagram.com/reel/DhU2LcasOAI/ — Kishkindha Kand | Part 2 | The Kingdom of the Vanaras (2026-12-24)
- https://www.instagram.com/reel/DhkcpCyB5Uc/ — Nishachara — When Darkness Awakens (2026-12-30)

## Method and caveats (read first)
- Reels were inspected logged-out in a browser, sampled roughly every 6–8 seconds. Timestamps below are approximate sample points (`c.`), **not** verified cut times; total durations are unverified.
- The footage appears landscape, rotated 90° in the portrait player — compose wide, deliver vertical by crop/reframe, and check titles survive the crop.
- Audio: epic orchestral/choral and chant-like vocals were heard; exact lyrics/dialogue are **unverified**.
- Character identities (e.g. “Ravana-type king”, “Rama/Lakshmana-type archers”) are **inference from context**, flagged wherever used. Observed design is separated from inference in every sheet.
- **Reel 2 (https://www.instagram.com/reel/DhN9C6uBAoO/) is age-restricted and was not inspected. Nothing about its content is claimed anywhere in this package.** It must be inspected (signed-in, by Alex) before anything is built from it.
- Exact AI tools used by @epicsanatantales are unknown. The workflow in `docs/style-bible.md` is labelled inference.

## Contents
- `docs/scene-breakdowns.md` — per-reel sampled scene breakdown + caption/scripture context
- `docs/style-bible.md` — palette, lighting, camera, architecture, costume, titles, audio, Kishkindha vs Lanka
- `characters/` — 11 character sheets with ready-to-paste prompts
- `scenes/` — 7 scene/world sheets with prompts
- `prompts/` — master style, templates, keyframe/motion, voice/music/title, negatives, consistency workflow
- `moodboard/` — offline HTML moodboard (colour swatches + scene cards linking to the reels; no downloaded frames) + markdown version
- `production/` — render-first checklist, QA checklist, shot tracker, proposed Hindi Hanuman–Ravana shot list (script only)

## How to use
1. Pick a world (Kishkindha daylight/devotion vs Lanka night/luxury/dread) in the style bible.
2. Generate **stills first** from character + scene prompts; lock one approved keyframe per character.
3. Animate short image-to-video clips from approved stills only; keep motion prompts small (push-in, haze, embers, cloth).
4. Grade everything to the shared gold/teal palette before editing; add gold serif titles last.

## Approval gate
**Nothing is generated, pushed to GitHub, or shared with anyone until Alex approves.** This package is text-only by design (render-first, limit-conscious). Any future reel: Hindi, a separate narrator, Hanuman speaks only his own dialogues and never narrates, and a cheap preview is approved before generation limit is spent.

## Google Drive
Working folder synced for real-time viewing:
https://drive.google.com/drive/folders/1yl7BtZNEbT1Pj2lSHKgQO0pdls_bvjgy
