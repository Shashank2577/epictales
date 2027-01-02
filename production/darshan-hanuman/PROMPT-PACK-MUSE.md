# PROMPT PACK — Muse AI Video Generation · Darshan Hanuman

Same film, same shots, adapted for generating inside Muse: image-reference
first, cheap preview first, one approved clip at a time. If any instruction
here conflicts with PRODUCTION.md, PRODUCTION.md wins.

> **Format:** 9:16 vertical · 1080×1920 delivery · 30s · 6 shots
> **Canonical:** `~/workspace/epictales-v2/repo/assets/canonical-sheets/hanuman.webp`
> **Face ref:** `~/workspace/epictales-v2/hanuman-face-ref.jpg`
> **Storyboard:** `~/workspace/epictales-v2/darshan-hanuman/storyboard/`
> **Helpers:** `~/workspace/epictales-v2/darshan-hanuman/helper-sheets/`

---

## 0. How Muse generation differs — read first

1. **Reference image is mandatory.** Attach canonical `hanuman.webp` to every
   Hanuman image/video generation. Add `hanuman-face-ref.jpg` for close shots
   (2, 4). Add the approved storyboard start frame when generating that shot's
   video. Never generate Hanuman from text alone — text-only previews were
   rejected and stay rejected.
2. **Preview-first, always (Alex's standing rule).** Order: script approval
   (free) → storyboard stills shown individually full-size → voice takes →
   ONE hero video clip (Shot 2) → remaining clips shot by shot. No batch
   video generation, no "generate all and pick".
3. **Show, don't batch.** Every storyboard frame and every clip is shown to
   Alex individually at full size. Grid/contact-sheet previews are unusable.
4. **Silent-first audio.** Generate video silent or ambience-only; narrator
   and Hanuman voices are separate approved takes laid in edit. Shot 4
   lip-sync is attempted only as specified in §6, with silent fallback.
5. **Log cost in numbers.** After each generation round report: clips/images
   generated, attempts used per shot, what passed/failed and why. No
   percentages, no vague "some limit used".
6. **Stop on drift.** If identity drifts, stop generating new shots, fix
   reference/prompt, retest the same shot. Volume is not progress.

### Reference attachment map

| Generation | Attach (in this order) | Why |
|------------|------------------------|-----|
| Storyboard Shots 2–5 (stills) | `hanuman.webp` (+ `hanuman-face-ref.jpg` for 2, 4) | Identity lock |
| Storyboard Shot 1 (still) | Helper lighting/palette sheet if available; no Hanuman | Place/palette only |
| Video Shot 2 (hero) | `hanuman.webp`, `hanuman-face-ref.jpg`, `storyboard/shot-2-reveal.webp` (+ `shot-2-reveal.webp (end pose)` if tool supports end frame) | Face + composition |
| Video Shot 3 | `hanuman.webp`, `storyboard/shot-3-kneeling.webp` | Identity + kneeling pose |
| Video Shot 4 | `hanuman.webp`, `hanuman-face-ref.jpg`, `storyboard/shot-4-closeup.webp` (+ end frame if supported) | Close-up face |
| Video Shot 5 | `hanuman.webp`, `storyboard/shot-5-poster.webp` (+ `shot-5-poster.webp (poster pose)` if supported) | Full figure + poster composition |
| Video Shot 1 | `storyboard/shot-1-door.webp` | Door/mist composition |
| Shot 6 end card | Nothing — build in edit/graphics | Generated text garbles |

If the Muse video tool accepts only one reference image, priority is:
storyboard start frame (it already carries canonical identity) > canonical
sheet > face ref. Say which was used in the attempt log.

---

## 1. Master identity block (paste verbatim into every Hanuman prompt)

```text
Use the attached canonical Hanuman reference image as the exact character
identity — same face, same muzzle shape, same proportions in every frame.
Dark brown matted damp fur in uneven clumps, matted dreadlocks, white
U-shaped tilak on forehead with red centre line, matte brown rudraksha bead
mala, pale ash smeared patchily on forehead edges, arms and chest fur, worn
faded red dhoti with frayed damp hem, long dark brown tail, eyes open, calm
moist eyes with torch catchlight. Gritty weathered creature realism,
photoreal, lived-in, desaturated blue-grey dawn, warm torch practical light
only. No crown, no shiny gold, no jewellery, no armour, no weapon.
```

## 2. Master negative block (paste verbatim; add shot negatives)

```text
Avoid: crown, shiny gold, gold jewellery, metallic ornament, armour, weapon,
mace, glowing or red or closed eyes, human face, cute monkey, cartoon, anime,
glossy CGI game character, clean fluffy or orange or glossy black fur, neat
haircut, bright crimson or new clean clothes, superhero pose, bodybuilder
muscles, childlike proportions, extra limbs, extra or missing tail, deformed
hands, extra fingers, modern objects, readable text, watermark, logo,
saturated orange-teal grade, studio lighting, bright white fog, smiling,
baring teeth, tears, halo, divine glow rays.
```

## 3. Global settings block (paste into every video prompt)

```text
Vertical 9:16 video, 1080x1920, cinematic photoreal, 24fps motion feel,
natural motion blur. Face in upper third of frame, clear of the top edge and
right edge; keep face and hands out of the lower subtitle area. Camera
movement exactly as described, no extra pan, orbit, zoom or shake. No
on-screen text, no subtitles, no captions in the generation — text is added
in edit. No speech unless the prompt explicitly quotes the one dialogue line.
```

**Duration handling:** ask for 1 second more than the timeline needs and
trim in edit. If the tool caps clip length below the ask (e.g. 5s), generate
the core movement within the cap and hold/trim in edit — do not stitch two
generations of the same shot together (identity seam). Note actual generated
duration in the log.

---

## 4. Storyboard still prompts (Gate G1 — generate & approve before video)

Generate one at a time, show individually full-size, save approved frames to
`storyboard/`. Start frames are mandatory; end frames for Shots 2, 4, 5.

### Shot 1 start — `storyboard/shot-1-door.webp`
```text
Vertical 9:16 cinematic still, 28-35mm lens feel. Carved ancient stone cave
door in Kishkindha at pre-dawn, wet rock, low mist drifting in foreground,
one burning torch left of the door, real flame. Desaturated blue-grey palette
(#2E3A42, #4A5A63, mist #8A9BA3), warm torch amber (#D98A2B) on wet stone.
Gritty weathered realism, moss in stone cracks. No character, no silhouette,
no text. [PASTE NEGATIVE BLOCK]
```

### Shot 2 start + end — `shot-2-reveal.webp` / `shot-2-reveal.webp (end pose)`
```text
[PASTE IDENTITY BLOCK] Vertical 9:16 cinematic medium shot still, 50mm lens
feel. START FRAME: Hanuman in the just-opened stone cave doorway, three-
quarter turned away, dust in torchlight, mist behind. END FRAME: same
Hanuman, same doorway, turned to face camera, calm direct gaze, eyes open,
white U tilak with red centre and rudraksha catching warm torch light from
camera-left, tail visible against stone, face in upper third. Desaturated
blue-grey dawn, torch practicals. No text. [PASTE NEGATIVE BLOCK]
```
Generate start and end as two separate stills with identical wording except
the pose sentence; check they are recognisably the same individual.

### Shot 3 start — `shot-3-kneeling.webp`
```text
[PASTE IDENTITY BLOCK] Vertical 9:16 cinematic medium close still, 50-85mm
lens feel, slightly high angle. Hanuman kneeling on wet stone at the cave
mouth, palms pressed together at chest in anjali, looking up off-camera to
the right, not at camera. Ash on fur, worn faded red dhoti, matte rudraksha.
Soft torch key from camera-left, blue-grey dawn fill from right, mist behind.
Face upper third, joined palms above lower subtitle area. No text.
[PASTE NEGATIVE BLOCK]
```

### Shot 4 start + end — `shot-4-closeup.webp` / `shot-4-closeup.webp (end pose)`
```text
[PASTE IDENTITY BLOCK] Vertical 9:16 cinematic close-up still, 85mm lens
feel, shallow depth of field, eyes sharp, face fills upper half of frame.
START FRAME: Hanuman looking off-camera right, mouth gently closed, about to
speak, humble expression. END FRAME: same close-up, head bowed very slightly,
line finished, calm breath, eyes still off-camera right, never into lens.
Warm torch key from camera-left at eye level, falloff to shadow right,
catchlight in both open eyes, blue-grey mist background. No text.
[PASTE NEGATIVE BLOCK]
```

### Shot 5 start + end — `shot-5-poster.webp` / `shot-5-poster.webp (poster pose)` (end = poster)
```text
[PASTE IDENTITY BLOCK] Vertical 9:16 cinematic wide still, 35mm lens feel.
START FRAME: Hanuman kneeling at the cave mouth, beginning to rise, mist and
blue-grey dawn behind, soft out-of-focus torch flame at foreground frame
edge. END FRAME / POSTER: same Hanuman standing still, grounded calm posture,
full figure, long tail visible, tilak and rudraksha readable, dawn rim light
on dreadlocks and shoulders, face readable not silhouette, torch flame soft
in foreground edge, face in upper third so 4:5 and 1:1 crops keep the face.
No text, no other figures. [PASTE NEGATIVE BLOCK]
```

### Shot 6 — no generation
End card built in edit: black `#0B0D0E`, `हनुमान · HANUMAN` muted flat gold
`#C9A86A`, Kishkindha sigil below, safe-zone centred (PRODUCTION.md §2.1).

---

## 5. Video prompts per shot

### Shot 1 — The Door (0:00–0:04 · ask 5s, trim 4s)
Attach: `storyboard/shot-1-door.webp`
```text
[PASTE GLOBAL SETTINGS] Animate the attached still: mist drifts slowly across
the foreground, torch flame flickers naturally, camera pushes in very slowly
toward the carved stone cave door, about 5 percent closer over the clip. Door
stays closed. Nothing else moves. No character appears. Silent, no speech,
no music, no text.
```
Shot negatives add: `door opening, figure in mist, glowing runes, temple tower`

### Shot 2 — Reveal (0:04–0:09 · ask 6s, trim 5s) ★ HERO / GATE G3 — generate first
Attach: `hanuman.webp`, `hanuman-face-ref.jpg`, `storyboard/shot-2-reveal.webp`
(+ end frame if supported)
```text
[PASTE IDENTITY BLOCK] [PASTE GLOBAL SETTINGS] Medium shot, 50mm lens feel,
in the stone cave doorway. The heavy stone door finishes grinding open beside
him, dust settling. Hanuman slowly turns his head and shoulders from
three-quarter away to face the camera over two full seconds, then holds a
calm direct gaze, eyes open, tilak and rudraksha catching torch light from
camera-left. Tail visible. Camera locked off, then almost imperceptible slow
push-in at the end. Quiet and reverent, not a superhero reveal. Silent, no
speech, no music, no text — narration added in edit.
```
Shot negatives add: `grinning, roaring, chest-beating, arms raised, jumping,
glowing doorway, faceless silhouette`

### Shot 3 — The Choice (0:09–0:15 · ask 7s, trim 6s)
Attach: `hanuman.webp`, `storyboard/shot-3-kneeling.webp`
```text
[PASTE IDENTITY BLOCK] [PASTE GLOBAL SETTINGS] Medium close shot, slightly
high angle. Hanuman kneels on wet stone, palms pressed together at chest,
looking up off-camera right, never at camera. Only movement: subtle natural
breathing and a very slow gentle camera push-in. Palms stay joined and
steady. Soft torch key from camera-left, blue-grey dawn fill, mist behind.
Devotion before power. Silent, no speech, no music, no text.
```
Shot negatives add: `looking at camera, palms apart, standing, closed-eye
meditation, floating, weapon in hand`

### Shot 4 — His Line (0:15–0:21 · ask 7s, trim 6s) — ONLY dialogue / lip-sync
Attach: `hanuman.webp`, `hanuman-face-ref.jpg`, `storyboard/shot-4-closeup.webp`
(+ end frame if supported)

**Attempt A — with dialogue (max 2 tries, only if tool supports speech):**
```text
[PASTE IDENTITY BLOCK] [PASTE GLOBAL SETTINGS] Locked-off close-up, 85mm lens
feel, face fills upper half of frame, eyes sharp. Hanuman looks off-camera
right and speaks quietly and humbly to someone unseen, never into the lens.
Small natural mouth movement, slow pace, slight head bow at the end, then
stillness and one calm breath. Torch key from camera-left, catchlight in both
open eyes. He speaks exactly this one Hindi line and nothing else, adult male
voice, gentle and grounded, no echo: "प्रभु, आपका कार्य ही मेरा धर्म है।"
(Prabhu, aapka karya hi mera dharm hai.) No narrator, no music, no text.
```

**Attempt B — silent fallback (default if A drifts in voice, words or lips):**
```text
[PASTE IDENTITY BLOCK] [PASTE GLOBAL SETTINGS] Locked-off close-up as above.
Mouth moves gently and quietly as if speaking one short humble line to
someone off-camera right, then slight bow and stillness. Completely silent
clip, no speech, no music, no text. Voice added in edit.
```
Lay Gate-G2-approved Hanuman take over Attempt B in edit. Prefer a true
voice over perfect lips every time.

Shot negatives add: `looking into camera, shouting, crying, smiling, head
shaking, cartoon dubbing lips, extra dialogue, booming god voice`

### Shot 5 — Poster Frame (0:21–0:26 · ask 6s, trim 5s)
Attach: `hanuman.webp`, `storyboard/shot-5-poster.webp` (+ end frame if supported)
```text
[PASTE IDENTITY BLOCK] [PASTE GLOBAL SETTINGS] Wide shot, 35mm lens feel, at
the cave mouth. Hanuman rises slowly from kneeling to standing over about
three seconds, then stands completely still in a grounded calm posture for
the final two seconds — a held poster frame. Mist and blue-grey dawn behind,
soft torch flame in foreground frame edge, dawn rim light, face readable,
tail visible. Camera pulls back very slowly during the rise, then locks off
for the hold. Silent, no speech, no music, no text, no other figures.
```
Shot negatives add: `levitating, triumphant arms raised, orange sunrise,
black silhouette, crowd, extra vanaras, flame covering face`

### Shot 6 — End Card (0:26–0:30)
No Muse video/image generation. Graphics in edit (see §4 Shot 6). If a sigil
mark is needed, generate it as a separate simple line-icon still, approve it
alone, and composite — never generate the full card with text.

---

## 6. Voice generation prompts (separate from video)

Generate/record as clean audio, approve at Gate G2 before Shot 4 work.
Keep 3 takes per line: `narr_L1_take1.wav`, `hanuman_line_take1.wav`, etc.

```text
NARRATOR — deep male Hindi narrator, 45-60, warm chest resonance, reverent
and intimate, slow pace with long pauses, clear standard Hindi. Speak exactly:
"किष्किंधा के द्वार के पीछे… एक सेवक रहता है, जिसकी शक्ति का कोई अंत नहीं।"
No music, no effects, dry close recording.
```
```text
NARRATOR — same voice. Three names, each separated by a full pause:
"पवन-पुत्र। अंजनी-सुत। हनुमान।" No music, dry close recording.
```
```text
NARRATOR — same voice, quiet conviction: "उसने शक्ति नहीं चुनी। उसने सेवा चुनी।"
Pause between sentences. No music, dry close recording.
```
```text
NARRATOR — same voice, true whisper, close to microphone: "दर्शन।"
No music, dry close recording.
```
```text
HANUMAN — adult male, quieter and humbler than a narrator, gentle grounded
voice, speaking to his lord off-camera, not to an audience. Slow, pause after
the first word. Speak exactly: "प्रभु, आपका कार्य ही मेरा धर्म है।"
No echo, no god-voice processing, no music, dry close recording.
```

Subtitles/transliteration for edit: PRODUCTION.md §4 (SRT skeleton included).
Music/SFX cues: PRODUCTION.md §5 — added in edit, never inside clips.

---

## 7. Consistency, seed & retry rules (Muse)

- **One variable at a time.** Identity wrong → strengthen reference (add face
  ref / use approved start frame) before rewriting prose. Action wrong →
  shrink movement. Composition wrong → fix storyboard still first.
- **Seed/settings:** if the tool exposes seed or style/consistency controls,
  record them per attempt and reuse for wording tweaks; change seed only for
  composition failures. If no seed is exposed, the approved start frame is
  your consistency anchor — always attach it.
- **Retry budget:** storyboard ≤2 attempts/frame, video ≤3 attempts/shot,
  Shot 4 dialogue ≤2 attempts then silent fallback. Hitting the budget means
  stop and report diagnosis + options to Alex, not silently continue.
- **Movement budget:** one main movement per clip. Turn + door + push-in in
  Shot 2 is the maximum complexity in this reel; everything else is simpler.
- **No extensions/stitches** for Hanuman shots. Generate over-length, trim.
  Extension only conceivable for Shot 1 mist/door, fresh generation preferred.
- **Transitions:** hard cuts; fade from black at start, fade to end card.
  No morph/dissolve transitions between Hanuman shots.
- **Check before next:** run CONSISTENCY-CHECKLIST.md on first/middle/last
  frames + full scrub of each clip before generating the next shot.
- **Attempt log (keep in this folder, e.g. `generation-log.md`):**
  `date · shot · tool/mode · references attached · prompt version · seed/settings · duration · pass/fail · drift notes · file name`

## 8. Muse session checklist

```text
[ ] G0 script approved · G1 storyboard approved individually full-size
[ ] References attached per §0 map (never text-only Hanuman)
[ ] G2 voices approved before Shot 4
[ ] Shot 2 hero clip → checklist → G3 to Alex before other clips
[ ] Shot 4: max 2 dialogue tries → silent fallback + approved VO
[ ] Shots 3, 5, 1 shot-by-shot with checklist each
[ ] Shot 6 graphics in edit · subtitles/music per PRODUCTION.md §4-5
[ ] Rough cut → G4 · final export 1080x1920 → G5 before sharing
[ ] Cost reported in numbers · attempt log updated
```

*End of PROMPT-PACK-MUSE.md*
