# Tool Notes (tool-agnostic)
We do **not** claim to know which tools @epicsanatantales uses. The method
below works across common tools; adapt syntax, keep tokens verbatim.

## Image tools (character/location/keyframe stills)
- Midjourney: use character reference (`--cref`) + style reference (`--sref`)
  with locked sheets; `--ar 9:16` for keyframes, `--ar 16:9` for sheets.
- Imagen / Gemini image / GPT image: attach sheet images and instruct
  "same character, same costume, new pose/scene"; iterate in conversation.
- Leonardo / Firefly / Ideogram: use image-to-image / character reference
  features; Ideogram is comparatively strong for title text, still verify.
- Stable Diffusion / Flux (local or hosted): fixed seed per character,
  IP-Adapter/character LoRA if available, ControlNet for pose/composition.

## Video tools (animate approved stills only)
- Kling / Runway / Luma / Pika / Veo / Hailuo: image-to-video from approved
  keyframe; prompt only motion + camera (see 04-keyframes-and-motion.md);
  shortest duration that covers the beat; lock aspect 9:16.
- Dialogue/lip-sync: prefer generating silent motion and adding Hindi VO in
  edit; if using native audio/lip-sync, verify speaker separation and Hindi
  pronunciation by ear before accepting a take.
- One shot at a time; review before next; no batch retries without Alex approval.

## Edit / finish (local, no generation cost)
- DaVinci Resolve / Premiere / CapCut: animatic, subtitles (Devanagari),
  grade (teal-gold / blue-orange), grain, bloom, title typeset, sound mix.
- Keep project files + exports out of git (see .gitignore); track decisions in
  production/shot-tracker.csv.
