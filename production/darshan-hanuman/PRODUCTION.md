# DARSHAN — Hanuman Portrait Reel · Production Bible

> **Episode:** Darshan Ep.1 — Hanuman · Kishkindha cave door
> **Format:** 9:16 vertical · 1080×1920 · 30 seconds · 6 shots
> **Language:** Hindi narration + one Hanuman dialogue line · Devanagari subtitles
> **Source script:** `~/workspace/proactivity/darshan-hanuman-preview.md`
> **Canonical identity:** `~/workspace/epictales-v2/repo/assets/canonical-sheets/hanuman.webp`
> **Face ref (secondary):** `~/workspace/epictales-v2/hanuman-face-ref.jpg`
> **Working folder:** `~/workspace/epictales-v2/darshan-hanuman/`
>   - `storyboard/` — approved start/end frames, shown individually at full size
>   - `helper-sheets/` — camera / lighting / palette helper sheets (see CAMERA-LIGHTING-HELPER.md)
> **Prompt packs:** `PROMPT-PACK-GOOGLE-FLOW.md` · `PROMPT-PACK-MUSE.md`
> **QA:** `CONSISTENCY-CHECKLIST.md` — no clip ships without passing it

---

## 0. The one-paragraph intent (read before generating anything)

A door opens in mist. Behind it is not a monster of power but a servant.
Thirty seconds, six shots, almost no movement for its own sake: stone,
torchlight, breath, a turn of the head, joined palms, one quiet line spoken
to someone off-camera, then a held poster frame. The reel must feel like
*peeking into Kishkindha at dawn*, not like a superhero trailer. If a clip
looks like polished mythological CGI, a game cinematic, or a shiny-gold
poster, it is wrong even if it is beautiful. Gritty, weathered, lived-in —
that is the whole look.

**Tone words (use in every prompt, every brief):**
`gritty weathered creature realism, desaturated blue-grey dawn, torch practicals,
mist, wet stone, ash, worn cloth, quiet devotion before power`

**Anti-tone words (use in every negative prompt):**
`polished, shiny gold, glossy CGI, superhero, cartoon, cute monkey, clean studio light,
saturated orange-teal blockbuster grade, crown, jewellery shine`

---

## 1. Identity lock — non-negotiable invariants

These come from canonical `hanuman.webp` and the approved v2 look. They do
not change between shots, panels, or generations. Only attire state, pose,
size in frame, and scene change — and in this reel even attire does not change.

| # | Invariant | Exact spec |
|---|-----------|------------|
| 1 | Face / muzzle | Same face and muzzle shape as canonical sheet in every frame. Long-ish muzzle, weathered skin on muzzle/ears/hands, not a human face, not a chimpanzee cartoon face. |
| 2 | Fur | Dark brown, matted, damp-looking, uneven clumps. Never black-glossy, never orange, never clean/fluffy. |
| 3 | Hair | Dreadlocks / matted locks falling from head, same silhouette as canonical. No neat haircut, no topknot change. |
| 4 | Tilak | White U-shaped tilak on forehead with a red centre line/dot, exactly as canonical. Always present, always readable in Shots 2–5. |
| 5 | Rudraksha | Rudraksha bead mala(s) around neck, matte brown beads. No gold chain, no pendant shine. |
| 6 | Ash | Ash smeared on forehead edges / arms / chest fur, pale grey-white, patchy. |
| 7 | Attire | Worn red dhoti, faded, frayed, damp at hem. No armour, no angavastram change, no embroidered border shine. |
| 8 | Tail | Long tail visible where framing allows (Shots 2, 3, 5), dark brown, natural curve, never missing in wide shots, never a second tail. |
| 9 | Eyes | Eyes open in every shot where face is visible. Calm, moist, catchlight from torch. Never closed in meditation pose, never glowing, never red. |
| 10 | Build | Powerful but lean-weathered vanara build, same proportions as canonical. Not bodybuilder-inflated, not childlike/small. |
| 11 | Palette / light | Desaturated blue-grey environment, warm torch practicals as the only warm source. See §7 palette. |
| 12 | Ornament | **No crown. No shiny gold. No jewellery shine.** Ever. This is a hard fail. |

**Reference rule:** Generate from the actual canonical image as image
reference / ingredient. Never from a text description of Hanuman alone.
Text-only Hanuman = rejected preview, per Alex's standing rule.

---

## 2. Shot table — the film on one page

Timeline is locked to 30.0s. Do not stretch shots to fit a generation;
trim generations to fit the timeline.

| Shot | Time | Dur | Framing (9:16) | Lens feel | Camera movement | Lighting | Audio in shot |
|------|------|-----|------------------|-----------|-----------------|----------|----------------|
| 1 The Door | 0:00–0:04 | 4s | Extreme wide → wide. Carved stone cave door centred, upper-middle third; mist foreground; one torch frame-left. No character. | 28–35mm equiv., deep focus, slight barrel of stone | Very slow push-in (dolly, ~5% scale over 4s). No pan. | Pre-dawn blue-grey ambient; single torch practical left, flicker; mist catches rim. | River + wind bed in from black; stone silence; narrator L1 |
| 2 Reveal | 0:04–0:09 | 5s | Medium shot. Door grinds open (first 1.5s), Hanuman revealed in doorway, turns head/shoulders to camera. Face in upper third, tilak readable. | 50mm equiv., shallow-ish, face sharp, stone soft | Locked-off with micro push-in after turn (last 2s). No orbit. | Torch key from camera-left, warm on tilak/rudraksha; blue-grey fill from mist behind; rim on dreadlocks/fur edge. | Stone grind, torch crackle; narrator L2 (three names, spaced) |
| 3 The Choice | 0:09–0:15 | 6s | Medium close, slightly high angle. Hanuman kneeling, palms joined (anjali), looking up off-camera right (toward Ram, unseen). Ash/worn cloth detail. | 50–85mm equiv., shallow depth | Slow arc of ≤10° OR locked + slow push-in. Pick one; do not combine. | Soft torch key left, lower intensity; dawn fill right; ash highlights; no shine on cloth/beads. | Music thins; cloth/fur rustle; narrator L3 |
| 4 His Line | 0:15–0:21 | 6s | Close-up. Face fills upper 55% of frame, muzzle/tilak/eyes sharp. Eyeline off-camera right, never into lens. Lip movement only here. | 85mm equiv., shallow, eyes sharp | Locked-off. Absolutely still. Breath is the movement. | Torch practical key left at eye level; gentle falloff to shadow right; catchlights both eyes. | Music almost out; room/cave tone; **Hanuman dialogue (only line)**; 1s silence after |
| 5 Poster Frame | 0:21–0:26 | 5s | Wide full figure at cave mouth. Hanuman rises to standing, mist + blue-grey dawn behind, torch flame foreground (soft, frame edge). Hold final 2s still. | 35mm equiv., deeper focus, figure sharp, foreground flame soft | Slow pull-back first 3s, then locked hold 2s. | Dawn backlight/rim through mist; torch foreground warm bokeh; silhouette edge + readable face (not pure silhouette). | Music resolves; wind; no dialogue. **Thumbnail frame lives here.** |
| 6 End Card | 0:26–0:30 | 4s | Black card. Devanagari + English name centred in safe zone, Kishkindha sigil below. No character. | — (graphic) | Static; fade in 0.5s, hold, fade to black last 0.5s | Matte black `#0B0D0E`; muted gold serif `#C9A86A` (flat, not metallic/shiny) | Narrator whisper L4; tanpura tail; river fades out |

### 2.1 Shot-by-shot detail

#### Shot 1 — The Door (0:00–0:04)
- **Picture:** Fade from black (0.4s). Carved stone cave door in mist, wet
  rock, river sound implied off-screen, one torch left of door. Nothing
  moves except mist, flame, and the slow push-in. No Hanuman, no silhouette
  tease, no glowing runes.
- **Purpose:** Place before person. Kishkindha as a door in a series of
  kingdom doors.
- **Subtitle (in at 0.6s, out at 3.9s):**
  - Devanagari: `किष्किंधा के द्वार के पीछे… एक सेवक रहता है, जिसकी शक्ति का कोई अंत नहीं।`
  - Transliteration: *Kishkindha ke dwar ke peeche… ek sevak rehta hai, jiski shakti ka koi ant nahi.*
  - Split for screen if needed: line 1 `किष्किंधा के द्वार के पीछे…` (0.6–1.8s),
    line 2 `एक सेवक रहता है, जिसकी शक्ति का कोई अंत नहीं।` (1.8–3.9s).
- **Fail if:** door looks like a temple gopuram, palace gate, fantasy RPG
  door, or has readable modern text/symbols; mist is white fog-machine
  bright; torch is a modern lantern.

#### Shot 2 — Reveal (0:04–0:09)
- **Picture:** Stone door grinds open (dust, small stones, torch flare from
  air movement). Hanuman inside doorway, three-quarter, turns to camera.
  Eyes open, direct but calm gaze by ~6.5s, hold. Tilak + rudraksha catch
  torchlight. Tail visible against stone/mist.
- **Purpose:** Identity hero shot. If this face is wrong, the reel is wrong.
  Generate and approve this shot first among video clips (Gate G3).
- **Subtitle:**
  - Devanagari: `पवन-पुत्र। अंजनी-सुत। हनुमान।`
  - Transliteration: *Pavan-putra. Anjani-sut. Hanuman.*
  - Timing: each name lands separately — `पवन-पुत्र।` 4.8s, `अंजनी-सुत।` 6.0s,
    `हनुमान।` 7.2s, hold to 8.9s. Subtitle can accumulate or replace; replace is cleaner.
- **Fail if:** face/muzzle drifts from canonical, tilak missing/wrong shape,
  crown/gold appears, eyes closed/glowing, turn becomes a superhero pose,
  grin/baring teeth.

#### Shot 3 — The Choice (0:09–0:15)
- **Picture:** Cut (not dissolve) to kneeling Hanuman, palms joined at chest,
  looking up off-camera right. Devotion before power. Ash on fur, worn red
  dhoti, rudraksha matte. Slight breath, palms steady — no trembling drama.
- **Purpose:** Character thesis in one pose.
- **Subtitle:**
  - Devanagari: `उसने शक्ति नहीं चुनी। उसने सेवा चुनी।`
  - Transliteration: *Usne shakti nahi chuni. Usne seva chuni.*
  - Timing: `उसने शक्ति नहीं चुनी।` 9.6–12.0s · `उसने सेवा चुनी।` 12.2–14.8s.
- **Fail if:** he looks into camera (eyeline must be up/off-camera), palms
  apart, standing, weapon/mace appears, ornament shine, clean new dhoti.

#### Shot 4 — His Line (0:15–0:21) — ONLY dialogue / ONLY lip-sync
- **Picture:** Close-up, locked camera. He speaks quietly to Ram off-camera
  right. Never to audience. Small mouth movement, humble, unhurried; eyes
  stay on off-camera point; slight head bow at end of line; then 1s held
  silence/breath before cut.
- **Dialogue:**
  - Devanagari: `प्रभु, आपका कार्य ही मेरा धर्म है।`
  - Transliteration: *Prabhu, aapka karya hi mera dharm hai.*
  - Timing: speak 15.8–19.6s approx. (slow, pauses after `प्रभु,`), hold
    19.6–21.0s. Subtitle in at 15.8s, out at 20.4s.
  - Subtitle style: same style as narrator lines; optionally prefix nothing —
    do not add `हनुमान:` speaker label on screen; the voice change tells it.
- **Fail if:** lip-sync is broad/cartoonish, voice is booming/godlike,
  eyeline hits lens, head shakes, tears, smile. Quiet is the performance.

#### Shot 5 — Poster Frame (0:21–0:26)
- **Picture:** Wide at cave mouth. Hanuman rises from kneel to standing
  (first ~2.5s), settles, mist and blue-grey dawn behind, torch flame soft
  in foreground edge. Final 2 seconds completely held — export this frame
  as thumbnail/poster (`storyboard/poster-frame.png`, 1080×1920 + 1080×1350 crop).
- **Subtitle:** None. Let the image breathe. (Optional, only if Alex asks:
  small `हनुमान` lower-third — default is no text.)
- **Fail if:** pure black silhouette (face must stay readable), dawn turns
  orange/saturated, flame covers face, rise becomes levitation/jump,
  tail missing, extra figures appear in mist.

#### Shot 6 — End Card (0:26–0:30)
- **Picture:** Fade to black. Centred, in safe zone:
  ```
  हनुमान · HANUMAN
      [Kishkindha sigil]
  ```
  Devanagari larger than English; muted flat gold `#C9A86A` on `#0B0D0E`;
  generous letter-spacing on HANUMAN; sigil simple line mark (cave-door arch
  + torch dot) — no shiny metallic render, no drop shadow glow.
- **Audio/subtitle:**
  - Devanagari: `दर्शन।` · Transliteration: *Darshan.*
  - Whispered narrator at ~26.8s. No on-screen subtitle needed (the card is
    the text); add `दर्शन।` subtitle only in the captioned/accessibility export.
- **Fail if:** gold looks metallic/3D, extra credits/logos/social handles
  baked in, sigil reads as a different franchise mark.

---

## 3. Voice casting & direction

### 3.1 Narrator (Shots 1, 2, 3, 6)
- **Cast:** Deep male Hindi narrator, 45–60 perceived age, warm chest
  resonance, unhurried. Sage-like is acceptable; movie-trailer announcer is not.
- **Accent/register:** Clear standard Hindi, soft Sanskritised words
  (`किष्किंधा`, `पवन-पुत्र`, `अंजनी-सुत`) pronounced cleanly, not over-enunciated.
- **Pace:** ~110–120 Hindi words/min equivalent; long pauses are written in
  (`…`, full stops between names). Do not fill pauses.
- **Emotion:** Reverent, intimate, as if speaking beside the viewer at dawn.
  Never shouting, never whispering except Shot 6.
- **Record/generate:** Dry close voice + very light cave/space reverb in mix
  (see §5). Generate/record each line as a separate take; pick takes before
  video lip-sync work (Gate G2). Keep 3 takes per line, label `narr_L1_take1.wav` etc.
- **Lines (exact, do not paraphrase):**
  1. `किष्किंधा के द्वार के पीछे… एक सेवक रहता है, जिसकी शक्ति का कोई अंत नहीं।`
  2. `पवन-पुत्र। अंजनी-सुत। हनुमान।`
  3. `उसने शक्ति नहीं चुनी। उसने सेवा चुनी।`
  4. (whisper) `दर्शन।`

### 3.2 Hanuman (Shot 4 only)
- **Cast:** Adult male, quieter and humbler than narrator; slightly younger
  perceived age; gentle, grounded, no god-voice processing, no echo boom.
- **Performance:** Speaks to Ram off-camera, not performing for audience.
  Volume low, pace slow, pause after `प्रभु,`. End of line settles downward,
  not a declaration to camera.
- **Line (exact):** `प्रभु, आपका कार्य ही मेरा धर्म है।`
  (*Prabhu, aapka karya hi mera dharm hai.*)
- **Hard rule:** Hanuman does **not** narrate any other shot. Narrator does
  not speak Shot 4. No other character voices. Ram is never heard or seen.

### 3.3 Voice workflow
1. Generate/record narrator L1–L4 + Hanuman line as clean WAV (48kHz).
2. Alex approves voices (Gate G2) before any lip-sync generation.
3. If using Veo/Flow native audio for Shot 4, the approved Hanuman take is
   the timing reference; if native voice drifts, generate Shot 4 silent and
   lay approved voice over in edit (preferred fallback — see prompt packs).
4. Never let a video model invent extra Hindi dialogue. Audio prompts must
   quote exact lines and say "no other speech".

---

## 4. Subtitles / captions

- **Burned-in subtitles** for the main export (most viewing is muted):
  Devanagari only on screen; transliteration lives in this doc / caption
  file, not burned in (keeps frame clean). Provide sidecar `.srt` with
  Devanagari + transliteration line for accessibility export.
- **Style:** Clean Devanagari sans/serif with full conjunct support
  (e.g. Noto Sans Devanagari / Tiro Devanagari), white `#F2EFE9`,
  subtle dark shadow or 55% black backing pill, centred.
- **Size/position:** ~44–52px at 1080 wide, max 2 lines, subtitle block top
  edge at ~y=1330, bottom edge above y=1540 (see safe zones §6). Never over
  face, never in bottom UI zone.
- **Timing:** Follow §2.1 timings; minimum on-screen 1.2s per chunk;
  no subtitle in Shot 5; Shot 6 card is its own text.

**SRT skeleton (adjust to final voice takes):**
```srt
1
00:00:00,600 --> 00:00:03,900
किष्किंधा के द्वार के पीछे… एक सेवक रहता है, जिसकी शक्ति का कोई अंत नहीं।
Kishkindha ke dwar ke peeche… ek sevak rehta hai, jiski shakti ka koi ant nahi.

2
00:00:04,800 --> 00:00:08,900
पवन-पुत्र। अंजनी-सुत। हनुमान।
Pavan-putra. Anjani-sut. Hanuman.

3
00:00:09,600 --> 00:00:14,800
उसने शक्ति नहीं चुनी। उसने सेवा चुनी।
Usne shakti nahi chuni. Usne seva chuni.

4
00:00:15,800 --> 00:00:20,400
प्रभु, आपका कार्य ही मेरा धर्म है।
Prabhu, aapka karya hi mera dharm hai.

5
00:00:26,800 --> 00:00:28,200
दर्शन।
Darshan.
```

---

## 5. Music & SFX cues (per shot)

**Music identity:** Sparse, dawn, devotional without melodrama. Tanpura drone
(D or E, pick one and stay), very sparse bansuri phrases (not continuous
melody), soft low mridangam/pakhawaj heartbeat only where marked, gentle
strings pad at low level in Shot 5 only. No choir swell, no trailer drums,
no electronic beats, no famous bhajan melody (rights + tone).

| Shot | Music | SFX / ambience | Mix note |
|------|-------|----------------|----------|
| 1 Door | Tanpura drone fades in under black; single bansuri note ~2.5s, decays | River (distant, left), wind in mist, torch crackle faint, birds: none or one distant call max | Ambience first, narrator on top; drone −18 LUFS under voice |
| 2 Reveal | Drone holds; low mridangam single soft stroke on door-open, then silence between names | Stone grinding, dust/small stones, torch flare whoosh (tiny), cloth/fur shift as he turns | Names must sit in near-silence; duck music −6dB under each name |
| 3 Choice | Bansuri short phrase 10–13s, then out; drone only | Kneel: cloth on stone, palms joining (soft skin/fur), breath | Intimate; no drum |
| 4 His Line | Music almost fully out; drone barely audible | Cave room tone, breath before line, tiny torch crackle far | Dialogue is the whole mix; 1s true quiet after line |
| 5 Poster | Drone + soft strings pad resolve; bansuri final phrase; one gentle mridangam pattern under rise, stops for hold | Wind rises slightly, torch foreground crackle, mist/dawn birds very distant in hold | Emotional peak is restraint; hold 2s with music sustaining, not swelling |
| 6 End Card | Drone tail decays to silence by 29.5s | River fades out; whisper dry-close | End on silence, not a sting |

**Loudness:** Integrated −14 LUFS (platform norm), true peak ≤ −1.0 dBTP,
dialogue intelligible on phone speaker at 50% volume. Check muted viewing:
subtitles alone must tell the story.

---

## 6. Export specs & safe zones

### 6.1 Master + platform exports
| Item | Spec |
|------|------|
| Canvas | 1080×1920 (9:16), square pixels, progressive |
| Frame rate | Generate/edit at 24fps cinematic master; platform export 30fps CFR (duplicate-frame conform, no motion interpolation). Keep both files. Never 60fps. |
| Codec | H.264 High Profile, yuv420p; master also keep ProRes/DNxHR or highest-quality source clips untouched |
| Bitrate | Platform: 16–20 Mbps VBR 2-pass, max 25 Mbps. Master archive: 35–50 Mbps or ProRes 422. |
| Audio | AAC-LC 320 kbps, 48 kHz stereo (mono-compatible mix); WAV master kept separately |
| Colour | Rec.709, limited range for platform file; no HDR. Grade: desaturated blue-grey, warm torch only (see palette §7). |
| Duration | 30.0s ±0.3s. First frame not pure black for >0.4s (hook), last frame black/card hold. |
| File names | `darshan-hanuman_master_1080x1920_24fps.mov` · `darshan-hanuman_platform_1080x1920_30fps.mp4` · `darshan-hanuman_captions.srt` · `poster-frame_1080x1920.png` |

### 6.2 Safe zones (1080×1920) — design every frame inside these
```
y=0    ┌──────────────────────────────┐  ← top edge
       │  TOP UI ZONE 0–220px         │  status / title / search overlay
y=220  │ ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄ │  keep faces/text below this
       │                              │
       │   FACE ZONE y 380–950        │  eyes ideally y 520–760
       │   (upper third, centred      │
       │    x 200–880)                │
       │                              │
       │   BODY / ACTION y 950–1330   │
       │                       ┌────┐ │  RIGHT RAIL x 940–1080
y=1330 │ ┄┄ SUBTITLE ZONE ┄┄┄ │icons│ │  like/comment/share rail
       │   y 1330–1540         └────┘ │  keep faces/hands out of rail
y=1540 │ ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄ │
       │  BOTTOM UI ZONE 1540–1920    │  caption, username, CTA, progress
y=1920 └──────────────────────────────┘
       x=0                        x=1080
       Left margin 60px · Right content margin 160px (rail) · Centre x=540
```
- Face/eyes: upper third, never under top UI, never behind right rail.
- Subtitles: y 1330–1540 only. Hands/palms (Shot 3) above subtitle zone.
- End-card text: centred at y ~820–1050, sigil below, all inside safe area.
- Poster frame must also crop cleanly to 1080×1350 (4:5) and 1080×1080 (1:1)
  without cutting face/tilak — keep face above y=950.

---

## 7. Palette (locked)

| Swatch | Hex | Use |
|--------|-----|-----|
| Cave black | `#0B0D0E` | End card, fade black, deepest shadow |
| Blue-grey shadow | `#2E3A42` | Mist shadow, stone in shade, grade base |
| Blue-grey mid | `#4A5A63` | Dawn ambient, wet stone midtone |
| Mist pale | `#8A9BA3` | Mist highlights, dawn behind figure (Shot 5) |
| Wet stone | `#3B3733` | Cave door / rock warm-grey |
| Fur dark brown | `#3A2A20` | Hanuman fur base (matted, damp) |
| Rudraksha | `#5C4033` | Beads, matte |
| Worn red dhoti | `#7A2E28` | Faded red cloth, never bright crimson |
| Tilak white | `#EDE6D6` | U tilak |
| Tilak red centre | `#9E2B25` | Centre line/dot |
| Ash | `#B8B2A8` | Ash smears |
| Torch amber | `#D98A2B` | Torch light on skin/fur/stone |
| Flame core | `#F2B14E` | Flame centre / catchlight warmth |
| Muted card gold | `#C9A86A` | End-card text only, flat — never on character |
| Subtitle white | `#F2EFE9` | Burned-in subtitles |

Grade rule: if orange/teal saturation creeps in, pull saturation down
globally first, then warm only torch-lit areas. Skin/fur must stay weathered.

---

## 8. Step-by-step production order (render-first, limit-safe)

Do not skip gates. Each gate is cheap; the step after it is expensive.

1. **G0 — Script lock (free).** Alex approves/edits this script + open choices
   (Hanuman first vs kand order; narrator deep vs sage; end-card Devanagari
   only vs Devanagari+English). Default if no reply: as drafted here.
2. **Storyboard frames (images only).** Generate 6 start frames (+ end frames
   for Shots 2, 4, 5) from canonical `hanuman.webp` as reference. Save in
   `storyboard/` as `shot-1-door.webp` … `shot-6-endcard.webp`. Show Alex
   **individually at full size** — never batched/grid.
3. **G1 — Storyboard approval.** Alex approves/edits frames. Fix identity in
   stills before spending any video generation. A wrong face in a still
   becomes a wrong face in motion, only more expensive.
4. **Helper sheets.** Build/confirm camera + lighting + palette helper sheets
   in `helper-sheets/` per CAMERA-LIGHTING-HELPER.md; use as ingredients/
   references alongside canonical sheet.
5. **Voice takes.** Generate/record narrator + Hanuman lines (§3). 
6. **G2 — Voice approval.** Alex picks narrator character + Hanuman take.
7. **Hero clip test — Shot 2 only.** Generate ONE video clip (Reveal).
   Check against CONSISTENCY-CHECKLIST.md frame by frame.
8. **G3 — Identity-in-motion approval.** Alex sees Shot 2 clip full-size.
   If identity drifts, stop and fix prompt/reference — do not generate the
   remaining shots hoping they will be better.
9. **Remaining clips, shot by shot.** Order: 4 (lip-sync risk) → 3 → 5 → 1.
   Shot 6 is graphics, no generation. Check each clip before the next.
10. **Rough cut.** Assemble 30s timeline, temp music/SFX, burned subtitles,
    loudness pass. Export platform spec.
11. **G4 — Rough-cut approval.** Alex watches full reel; notes on pacing,
    voice, subtitle timing.
12. **Final polish.** Grade to palette, audio mix, poster frame export,
    SRT sidecar, master + platform exports (§6.1).
13. **G5 — Final approval.** Only then share/post anywhere. Show Alex before
    sharing with anyone else, per standing rule.
14. **Archive.** Keep canonical ref, approved storyboard, prompts used
    (exact text + seed/settings), voice takes, project file, masters together
    in `darshan-hanuman/`. Sync to Drive folder file-by-file if Alex asks
    (replace content, same links; zip is backup only).

### Cost / limit notes
- **Render-first always:** text → stills → voice → one hero clip → rest.
  Never batch-generate all 6 video clips unapproved.
- Budget generations as: storyboard ≤2 attempts/frame before re-briefing;
  video ≤3 attempts/shot, then stop and diagnose (reference? prompt?
  motion too big?) instead of burning limit on retries. Log every attempt:
  date, tool, prompt version, seed/settings, result pass/fail + reason.
- Prefer shorter generations trimmed to timeline over long generations
  "extended" repeatedly — extensions drift identity (see prompt packs).
- Shot 6 and subtitles/poster are graphics/edit work: near-zero generation cost.
- Report cost in numbers (clips generated, attempts used), not percentages,
  with honest caveats about estimates.
- If a tool offers 720p generation cheaper: generate 720×1280 for approval,
  regenerate/upscale only approved shots to 1080×1920 delivery.

---

## 9. Approval gates summary

| Gate | What Alex approves | Blocks | If rejected |
|------|--------------------|--------|-------------|
| G0 Script | 6-shot script, voices concept, end card | Storyboard | Edit text only, regenerate nothing |
| G1 Storyboard | 6 frames individually full-size | Voice + video | Fix stills; identity locked here |
| G2 Voice | Narrator + Hanuman takes | Lip-sync / Shot 4 | Re-cast/re-take audio only |
| G3 Hero clip | Shot 2 video, identity in motion | Other clips | Fix prompt/reference, retest Shot 2 only |
| G4 Rough cut | Full 30s with subs/music | Final polish | Edit/pacing notes |
| G5 Final | Master + platform export + poster | Sharing/posting | Polish notes, no new generation unless agreed |

**Standing rules that apply throughout:** previews from actual reference
images, not text alone · sheets/frames shown individually full-size ·
face/body identity locked, only pose/scene changes · one canonical face ·
show Alex before sharing with anyone · cheap preview before video limit.

---

## 10. File map for this folder

```
darshan-hanuman/
├── PRODUCTION.md                  ← this file
├── PROMPT-PACK-GOOGLE-FLOW.md     ← Veo / Flow copy-paste prompts
├── PROMPT-PACK-MUSE.md            ← Muse video generation prompts
├── CONSISTENCY-CHECKLIST.md       ← identity QA, drift checks, diagrams
├── CAMERA-LIGHTING-HELPER.md      ← per-shot framing/lighting plots
├── storyboard/                    ← approved start/end frames + poster
└── helper-sheets/                 ← camera/lighting/palette helper images
```

*End of PRODUCTION.md*
