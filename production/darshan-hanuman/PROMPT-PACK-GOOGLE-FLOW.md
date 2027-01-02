# PROMPT PACK — Google Flow (Veo) · Darshan Hanuman

Copy-paste ready. One block per shot. Do not paraphrase the identity block —
paste it verbatim every time; consistency comes from repetition.

> **Format:** 9:16 vertical · 1080×1920 delivery (generate highest 9:16 the
> tool offers, minimum 720×1280 for approval) · 24fps feel
> **Timeline:** 6 shots, 0–30s (see PRODUCTION.md §2)
> **Rule:** Approve storyboard stills first (Gate G1), then Shot 2 hero clip
> (Gate G3), then the rest shot by shot. Never batch all clips.

---

## 0. Ingredients / reference list (upload once, reuse everywhere)

Upload to Flow as Ingredients and name them exactly like this, so prompts
can refer to them by name:

| Ingredient name | File | Role |
|-----------------|------|------|
| `HANUMAN-CANONICAL` | `repo/assets/canonical-sheets/hanuman.webp` | **Primary identity.** Same face/muzzle/fur/tilak/rudraksha/dhoti in every shot. |
| `HANUMAN-FACE` | `hanuman-face-ref.jpg` | Secondary face close reference for Shots 2 & 4 only. |
| `HELPER-CAMERA` | `helper-sheets/character-turnaround.webp (+ face-expressions.webp)` (build per CAMERA-LIGHTING-HELPER.md) | 9:16 framing / safe-zone guide. Reference for composition, not a style to copy literally. |
| `HELPER-LIGHTING` | `helper-sheets/lighting-reference.webp` | Torch-left key, blue-grey fill, palette swatches. |
| `SHOT1-START` … `SHOT5-START` | `storyboard/shotN-start.png` | Approved start frame per shot (Frames-to-Video). |
| `SHOT2-END`, `SHOT4-END`, `SHOT5-END` | `storyboard/shotN-end.png` | Approved end frame where the pose changes (turn / bow / rise). |

**How to use in Flow:**
- **Text-to-Video:** only for Shot 1 (no character). Everything with Hanuman
  uses Ingredients and/or Frames-to-Video.
- **Ingredients-to-Video:** Shots 2, 3, 5 — `HANUMAN-CANONICAL` (+ helper
  sheets) so identity is carried by image, not words.
- **Frames-to-Video (first + last frame):** Shots 2, 4, 5 preferred — lock
  both ends of the movement, let Veo interpolate the middle. This is the
  strongest anti-drift setup.
- **Extend:** avoid for identity shots; see §8. Generate the needed seconds
  in one clip and trim.
- If Flow offers a seed / consistency control, fix one seed per shot across
  retries and log it; change seed only when composition is wrong, change
  prompt when identity/action is wrong (see §7).

---

## 1. Master identity block (paste into every Hanuman prompt)

```text
IDENTITY LOCK — same character as ingredient HANUMAN-CANONICAL in every frame:
Hanuman, powerful lean weathered vanara, same face and same muzzle shape as the
reference, dark brown matted damp fur in uneven clumps, matted dreadlocks,
white U-shaped tilak on forehead with red centre line, matte brown rudraksha
bead mala around neck, pale ash smeared patchily on forehead edges, arms and
chest fur, worn faded red dhoti with frayed damp hem, long dark brown tail,
eyes open, calm moist eyes with torch catchlight. Gritty weathered creature
realism, photoreal, lived-in. Desaturated blue-grey dawn environment, warm
torch practical light only. No crown, no shiny gold, no jewellery, no armour.
```

## 2. Master negative prompt (paste into every shot; add shot negatives)

```text
NEGATIVE: crown, shiny gold, gold jewellery, metallic ornament, armour, weapon,
mace, glowing eyes, red eyes, closed eyes, human face, cute monkey, cartoon,
anime, CGI game character, glossy fur, clean fluffy fur, orange fur, black
glossy fur, neat haircut, bright crimson cloth, new clean clothes, superhero
pose, bodybuilder muscles, childlike proportions, extra limbs, extra tail,
missing tail in wide shot, deformed hands, extra fingers, modern objects,
modern lantern, readable text, watermark, logo, saturated orange-teal grade,
studio lighting, white fog, smiling, baring teeth, tears
```

## 3. Global settings (every generation)

```text
Aspect ratio 9:16 vertical. Duration as specified per shot (generate 1s longer
than timeline need, trim in edit). Cinematic photoreal, 24fps motion feel,
natural motion blur, no slow-motion unless specified. Camera movement exactly
as specified — no extra pan, orbit, zoom or shake. Face in upper third of
frame, clear of top 220px and right-edge icon rail; subtitles will occupy
lower area y1330-1540, keep face and hands above it. No on-screen text,
no subtitles, no captions burned into generation — text is added in edit.
```

---

## 4. Shot 1 — The Door (0:00–0:04 · generate 5s, trim to 4s)

**Mode:** Text-to-Video (or Frames-to-Video from `SHOT1-START` once approved).
**Audio:** ambience only; narrator added in edit (preferred) — see §9.

```text
9:16 vertical cinematic shot, 28-35mm lens feel, deep focus. Black fades in to
a carved ancient stone cave door in Kishkindha at pre-dawn, wet rock, thick
low mist drifting slowly across the foreground, one burning torch on the left
side of the door with a real flickering flame. Desaturated blue-grey palette
(#2E3A42, #4A5A63, mist #8A9BA3), warm torch amber light (#D98A2B) pooling on
wet stone. Slow steady push-in toward the door, about 5 percent closer over
the shot, no pan, no tilt, no shake. No character, no silhouette, no animals.
Gritty weathered realism, damp stone texture, moss in cracks. No text.
```

```text
AUDIO: distant river, soft wind through mist, faint torch crackle. No speech,
no music, no birdsong chorus.
```

**Shot negatives add:** `temple tower, gopuram, palace gate, fantasy runes,
glowing symbols, doorway opening, figure in mist`

---

## 5. Shot 2 — Reveal (0:04–0:09 · generate 6s, trim to 5s) ★ HERO / GATE G3

**Mode:** Frames-to-Video `SHOT2-START → SHOT2-END` + Ingredients
`HANUMAN-CANONICAL`, `HANUMAN-FACE`, `HELPER-LIGHTING`.
**Generate this first. Approve before any other Hanuman clip.**

```text
[PASTE MASTER IDENTITY BLOCK]

9:16 vertical cinematic medium shot, 50mm lens feel. Inside a carved stone
cave doorway in mist at dawn, Hanuman stands three-quarter turned away, then
slowly turns his head and shoulders to face the camera and holds a calm direct
gaze, eyes open. The heavy stone door has just ground open beside him, dust
settling in torchlight. White U tilak with red centre and matte rudraksha
beads catch warm torch light from camera-left; desaturated blue-grey mist
fills the background; rim light on dreadlocks and fur edge. Long tail visible
against stone. Face in upper third of frame. Camera locked off, then an
almost imperceptible slow push-in in the final two seconds. No orbit, no
shake. Quiet, reverent, not a superhero reveal. No text, no subtitles.
```

```text
AUDIO: heavy stone grinding open then settling, small stones falling, torch
crackle, soft cloth and fur movement as he turns. No speech in this clip —
narration is added in edit. No music.
```

**Shot negatives add:** `grinning, baring teeth, roaring, chest-beating,
arms raised, jumping, glowing doorway, backlit silhouette with no face detail`

**Timing inside clip:** door movement 0–1.5s · turn 1.5–3.5s · held gaze
3.5–6s. If Veo rushes the turn, regenerate with "very slow turn over two
full seconds" rather than speeding/slowing in edit (speed ramps smear fur).

---

## 6. Shot 3 — The Choice (0:09–0:15 · generate 7s, trim to 6s)

**Mode:** Ingredients-to-Video (`HANUMAN-CANONICAL`, `HELPER-CAMERA`,
`HELPER-LIGHTING`) or Frames-to-Video from `SHOT3-START`.

```text
[PASTE MASTER IDENTITY BLOCK]

9:16 vertical cinematic medium close shot, 50-85mm lens feel, slightly high
angle. Hanuman kneeling on wet stone inside the cave mouth, palms pressed
together at his chest in anjali, looking up toward someone off-camera to the
right — he does not look at the camera. Ash visible on fur, worn faded red
dhoti, matte rudraksha, no ornament shine. Soft warm torch key light from
camera-left, cool blue-grey dawn fill from the right, mist behind him.
Slow gentle push-in only, no arc combined with push. Subtle natural breathing,
palms steady. Devotion before power, quiet and humble. Face in upper third,
joined palms above the lower subtitle area. No text, no subtitles.
```

```text
AUDIO: quiet cave ambience, faint torch crackle, soft cloth on stone, calm
breathing. No speech — narration is added in edit. No music.
```

**Shot negatives add:** `looking at camera, palms apart, standing, weapon,
mace in hand, meditating with closed eyes, floating, halo, divine glow rays`

---

## 7. Shot 4 — His Line (0:15–0:21 · generate 7s, trim to 6s) — ONLY lip-sync

**Mode:** Frames-to-Video `SHOT4-START → SHOT4-END` + `HANUMAN-CANONICAL` +
`HANUMAN-FACE`. Closest framing = highest drift risk; shortest movement.

### 7a. Preferred: native dialogue attempt (max 2 tries)
```text
[PASTE MASTER IDENTITY BLOCK]

9:16 vertical cinematic close-up, 85mm lens feel, shallow depth of field,
eyes sharp. Hanuman's face fills the upper half of frame. He looks off-camera
to the right, speaking quietly and humbly to someone unseen — never looking
into the lens. Small natural mouth movement, unhurried, slight bow of the
head at the end of the line, then stillness and one calm breath. Warm torch
practical key light from camera-left at eye level, gentle falloff into shadow
on the right side of the face, catchlight in both open eyes, desaturated
blue-grey background mist. Camera completely locked off, no movement at all.
No text, no subtitles.
```

```text
DIALOGUE — Hanuman speaks exactly this one Hindi line, quietly, humbly, slow
pace, pause after the first word, adult male voice, gentle and grounded, no
echo, no god-voice effect, no other speech by anyone:
"प्रभु, आपका कार्य ही मेरा धर्म है।"
Transliteration for pronunciation: Prabhu, aapka karya hi mera dharm hai.
AUDIO besides dialogue: faint cave room tone and distant torch crackle only.
No music, no narrator.
```

### 7b. Fallback (use without hesitation if voice/lips drift): silent clip
Same visual prompt, replace dialogue block with:
```text
AUDIO: no speech at all, silent mouth movement only as if speaking quietly,
faint cave room tone. Voice will be added in edit.
```
Then lay the Gate-G2-approved Hanuman voice take over in edit and nudge
timing so mouth movement roughly matches. A quiet line over a near-still
close-up forgives a lot; a wrong voice does not.

**Shot negatives add:** `looking into camera, broad mouth movement, shouting,
crying, smiling, head shaking, dubbed cartoon lips, extra dialogue, narrator voice`

---

## 8. Shot 5 — Poster Frame (0:21–0:26 · generate 6s, trim to 5s)

**Mode:** Frames-to-Video `SHOT5-START → SHOT5-END` + `HANUMAN-CANONICAL`.

```text
[PASTE MASTER IDENTITY BLOCK]

9:16 vertical cinematic wide shot, 35mm lens feel. Hanuman rises slowly from
kneeling to standing at the mouth of the stone cave, then stands still in a
calm grounded posture, long tail visible, worn red dhoti, rudraksha and white
U tilak with red centre readable. Behind him, mist and desaturated blue-grey
dawn (#4A5A63, #8A9BA3); in the near foreground at the frame edge, a soft
out-of-focus torch flame. Dawn rim light on dreadlocks, shoulders and fur
edge; face still readable, not a black silhouette. Camera pulls back very
slowly for three seconds, then locks off completely for a held final two
seconds — a poster frame. No text, no subtitles, no other figures.
```

```text
AUDIO: wind in mist, foreground torch crackle, very distant dawn birds.
No speech, no music in clip — music is added in edit.
```

**Shot negatives add:** `levitating, jumping, arms raised triumphantly,
orange sunrise, saturated sky, pure black silhouette, crowd, army, extra
vanaras, flame covering face`

**After approval:** export held frame as `storyboard/poster-frame.png`
1080×1920; check 4:5 and 1:1 crops keep face/tilak.

## 9. Shot 6 — End Card (0:26–0:30 · DO NOT GENERATE)

Build in edit/graphics, never in Veo (text will garble):
- Black `#0B0D0E`, centred `हनुमान · HANUMAN` in muted flat gold `#C9A86A`,
  Devanagari larger, HANUMAN letter-spaced, Kishkindha sigil (simple cave-arch
  + torch-dot line mark) below, all inside safe zone y 820–1150.
- Fade in 0.5s, hold, fade out last 0.5s. Whispered `दर्शन।` in audio mix.

---

## 10. Audio / dialogue strategy (all shots)

1. **Default: generate clips with ambience/SFX only, add voices in edit.**
   Narrator lines L1–L3 + whisper and the Hanuman line are approved takes
   (Gate G2) laid over picture. This guarantees exact Hindi, exact voice,
   exact timing — the three things native audio most often drifts.
2. **Exception:** Shot 4 native dialogue may be attempted (7a) for lip-sync,
   max 2 tries, only with the exact quoted line. Any extra/wrong words =
   reject clip, switch to 7b fallback.
3. Every audio prompt must end with `No other speech.` Music is always
   added in edit (PRODUCTION.md §5), never generated inside clips, so cues
   can duck under narration.

## 11. Consistency, seed & retry rules

- **Same ingredients, same identity block, same negatives** every attempt.
  Change one variable at a time and log it: date · shot · mode · ingredients ·
  seed/settings · prompt version · pass/fail + drift reason.
- **Seed:** if Flow exposes seed, fix seed per shot for retries that tweak
  wording; change seed only when composition/pose is fundamentally wrong.
  A good seed with a bad prompt is still bad — fix words first.
- **Retry budget:** max 3 video attempts per shot, then stop and diagnose:
  Is the start frame itself off-model? Is movement too large (turn + push +
  door all at once)? Is framing too close for the reference? Shrink the
  movement before spending attempt 4.
- **Motion size rule:** one main movement per clip (turn OR rise OR push-in
  emphasis). Compound movement is the top cause of face drift.
- **Check every clip** against CONSISTENCY-CHECKLIST.md (first/middle/last
  frame + scrub) before generating the next shot.
- **Extension guidance:** do not use Extend to lengthen Hanuman shots —
  identity, tilak and fur degrade across extensions and seams show in mist.
  Generate 1s over length and trim. Extend is acceptable only for Shot 1
  (door/mist, no character) if push-in needs more time, and even then prefer
  a fresh longer generation.
- **Transitions:** hard cuts between all shots (door→reveal may cut on stone
  sound). No dissolves, morphs, whip-pans or AI transition effects — they
  melt identity. Fade only at 0:00 (from black) and Shot 6.
- **Upscale last:** approve at generation resolution, upscale/export only
  approved clips to 1080×1920. Never upscale a maybe.

## 12. Flow session checklist (copy into session notes)

```text
[ ] Ingredients uploaded/named: HANUMAN-CANONICAL, HANUMAN-FACE,
    HELPER-CAMERA, HELPER-LIGHTING, SHOT*-START/END
[ ] 9:16 set · duration per shot set · identity block + negatives pasted
[ ] Shot 2 generated first → checklist → Gate G3 to Alex
[ ] Shot 4 dialogue max 2 native tries → fallback silent + VO if needed
[ ] Shots 3, 5, 1 in that order, checklist each
[ ] Shot 6 built in edit, not generated
[ ] All attempts logged (seed/settings/result) · approved clips downloaded
    at highest quality, named shotN_takeN_approved.mp4
```

*End of PROMPT-PACK-GOOGLE-FLOW.md*
