# CONSISTENCY CHECKLIST · Darshan Hanuman

Use for every storyboard frame and every video clip. A clip passes only if
**every** hard-fail item is absent and every invariant is present where
framing shows it. "Mostly right" = fail; regenerate or fix the still first.

> Canonical: `repo/assets/canonical-sheets/hanuman.webp` ·
> Face ref: `hanuman-face-ref.jpg` · Script/timeline: PRODUCTION.md §2
> Check method: first frame + middle frame + last frame at full size,
> then full scrub at 0.5×, then watch once at speed with sound off.

---

## 1. Identity invariants — must be present

Tick per clip. Mark N/A only where framing genuinely hides the item
(e.g. tail in Shot 4 close-up).

- [ ] **Face/muzzle:** same face and muzzle shape as canonical; recognisably
      the same individual as Shot 2 hero clip. No human face, no chimpanzee
      cartoon face, muzzle length/width unchanged.
- [ ] **Fur:** dark brown `#3A2A20` family, matted, damp clumps. Not black-
      glossy, orange, grey, clean or fluffy.
- [ ] **Dreadlocks:** matted locks, same silhouette as canonical; no neat
      haircut, no new topknot, no bald patches appearing/disappearing.
- [ ] **Tilak:** white U-shape `#EDE6D6` with red centre `#9E2B25`, correct
      position/size, readable in Shots 2–5, does not morph/fade mid-clip.
- [ ] **Rudraksha:** matte brown `#5C4033` bead mala present, beads stay
      beads (no melting into chain/pendant), no shine.
- [ ] **Ash:** pale `#B8B2A8` patchy smears on forehead edges/arms/chest;
      present but not white face-paint, not absent in close shots.
- [ ] **Dhoti:** worn faded red `#7A2E28`, frayed/damp hem, same garment
      every shot; no armour, no new angavastram, no bright crimson, no
      embroidered shine border.
- [ ] **Tail:** one long dark-brown tail, visible in wide/medium shots
      (2, 3, 5), natural curve/movement; never missing there, never doubled.
- [ ] **Eyes:** open wherever face is visible, calm, moist, torch catchlight;
      eyeline correct per shot (2: to camera after turn · 3/4: up/off-camera
      right, never lens · 5: calm, toward dawn/camera-neutral).
- [ ] **Build/proportions:** powerful lean-weathered vanara, same as
      canonical; no bodybuilder inflation, no childlike shrink, head/body
      ratio stable across clip.
- [ ] **Hands/palms:** correct finger count, palms truly joined in Shot 3,
      no melting/fusing with chest or each other.
- [ ] **Palette/light:** desaturated blue-grey environment, warm torch
      practicals only; fur/skin weathered, no glossy CGI sheen.

## 2. Negative invariants — hard fails (any one = reject clip)

- [ ] No crown, mukut, helmet or head ornament
- [ ] No shiny gold anywhere on character (jewellery, border, pendant, belt)
- [ ] No armour, weapon, mace/gada, bow, sword
- [ ] No glowing/red/closed eyes; no halo or divine glow rays
- [ ] No grin, bared teeth, roar, tears, shouting expression
- [ ] No extra limbs/fingers/tail; no missing tail in wide shots
- [ ] No second character (Ram, vanaras, crowd, faces in mist)
- [ ] No modern objects, modern lantern, readable text, watermark, logo
- [ ] No saturated orange-teal grade, orange sunrise, bright white fog
- [ ] No studio lighting, beauty-filter skin/fur smoothing
- [ ] No superhero pose (arms raised, chest-beat, levitation, jump)
- [ ] No face morphing mid-clip (scrub: features must not swim/drift)
- [ ] No extra/invented dialogue; narrator never in Shot 4, Hanuman never
      narrating other shots; exact Hindi lines only (PRODUCTION.md §3)

## 3. Per-clip drift checks

### All clips
- [ ] First/middle/last frames each pass §1–2 at full size
- [ ] Scrub 0.5×: tilak, muzzle, dreadlock silhouette, rudraksha stable;
      fur does not boil/shimmer excessively; background stone/mist coherent
- [ ] Camera movement matches brief exactly (no bonus pan/orbit/shake/zoom)
- [ ] Face in upper third, clear of top 220px + right rail; hands/face clear
      of subtitle zone y1330–1540 (diagram §6)
- [ ] Duration ≥ timeline need (trim, never stretch/speed-ramp to fit)
- [ ] No burned-in text/subtitles from generation

### Shot 1 — Door (0–4s)
- [ ] No character/silhouette/face in mist; door stays closed
- [ ] Single torch left, flame natural; mist blue-grey, not white
- [ ] Push-in slow/steady; stone carved, ancient, no runes/gopuram/palace

### Shot 2 — Reveal (4–9s) ★ identity hero
- [ ] Turn is slow (~2s), ends in calm direct gaze, eyes open, held
- [ ] Tilak + rudraksha catch torchlight; tail visible; door/dust believable
- [ ] This face becomes the reference for judging Shots 3–5 — save a still

### Shot 3 — Choice (9–15s)
- [ ] Kneeling, palms joined at chest entire clip, eyeline up/off-camera
- [ ] Ash/worn cloth readable; breathing subtle; no standing/floating

### Shot 4 — His Line (15–21s) — only lip-sync
- [ ] Locked camera; eyeline off-camera right whole clip, never lens
- [ ] Mouth movement small/quiet; exact line only, or silent fallback clip
- [ ] Slight bow at end + held breath; no tears/smile/head-shake
- [ ] Voice (if native) humble/quiet — booming/god voice = reject, use VO

### Shot 5 — Poster (21–26s)
- [ ] Rise is grounded (no levitation), settles to still hold ≥2s
- [ ] Face readable (not silhouette), tail visible, flame not covering face
- [ ] Final held frame works as poster: 9:16 + 4:5 + 1:1 crops keep face

### Shot 6 — End Card (26–30s, graphics)
- [ ] `हनुमान · HANUMAN` correct Devanagari, muted flat gold `#C9A86A`
- [ ] Sigil simple line mark; no metallic/3D gold, no extra logos/handles
- [ ] Text inside safe zone; fade in/out clean; whisper `दर्शन।` timed

## 4. Retry rules

1. **Budget:** storyboard ≤2 attempts/frame · video ≤3 attempts/shot ·
   Shot 4 native dialogue ≤2, then silent + approved voice-over.
2. **Diagnose before retrying.** Name the failure class:
   - *Identity* (face/tilak/fur wrong) → add/strengthen image reference,
     use approved start frame, simplify movement. Do not just re-roll.
   - *Action* (pose/eyeline/movement wrong) → shrink to one movement,
     restate eyeline/pose in first sentence of prompt.
   - *Composition* (framing/safe zones wrong) → fix storyboard still first;
     video cannot fix a wrong still.
   - *Light/palette* (shiny/saturated) → restate palette hexes + negatives;
     check helper lighting sheet is attached.
   - *Audio* (wrong words/voice) → stop native audio; silent clip + VO.
3. **One variable per retry**, logged: date · shot · tool/mode · references ·
   prompt version · seed/settings · result · drift class.
4. **Seed:** reuse seed for wording tweaks if tool exposes it; change seed
   only for composition failures. No seed control → approved start frame is
   the anchor, always attached.
5. **Stop rule:** budget exhausted or same drift twice → stop, report to
   Alex with diagnosis + options (new still / simpler movement / different
   tool). Never burn limit on silent repeat retries, never batch-regenerate
   other shots to compensate.
6. **Approval order:** Shot 2 passes + Gate G3 before Shots 3–5 generate.
   Each subsequent clip checked before the next is generated.

## 5. Helper sheet usage map

Helper sheets live in `helper-sheets/` (specs: CAMERA-LIGHTING-HELPER.md).
They guide composition/light; canonical sheet governs identity. If a helper
sheet and canonical sheet ever conflict on the character, canonical wins.

| Helper sheet | File | Use in | How |
|--------------|------|--------|-----|
| Camera/framing | `helper-sheets/character-turnaround.webp (+ face-expressions.webp)` | Storyboard 2–5, video 2,3,5 | Ingredient/reference for 9:16 framing, face upper-third, safe zones. Prompt: "match framing guide composition, do not copy diagram lines/text into image." |
| Lighting/palette | `helper-sheets/lighting-reference.webp` | All shots, esp. 1,2,5 | Torch-left key, blue-grey fill, palette hexes. Prompt: "match lighting plot and palette swatches." |
| Face/identity | canonical `hanuman.webp` + `hanuman-face-ref.jpg` | All Hanuman shots (face ref: 2,4) | Primary identity ingredient; never optional. |
| Storyboard start/end | `storyboard/shotN-start.png` etc. | Matching video shot | First-frame (and last-frame) lock; strongest anti-drift tool. |
| Poster frame | `storyboard/poster-frame.png` (from Shot 5 hold) | Thumbnail, end-card check, series template | Export after Shot 5 approval; reuse composition for future Darshan episodes. |

Diagram-copy guard: if generation starts drawing safe-zone lines, arrows or
swatch boxes into the picture, remove helper sheet from ingredients and put
its content in words instead (prompt packs already spell it out).

## 6. Diagrams — safe zones, face, subtitles (9:16, 1080×1920)

```
        x=0        x=200       x=540       x=880  x=940   x=1080
y=0     ┌───────────────────────────────────────────────────┐
        │ TOP UI ZONE (0-220) — no face, no text            │
y=220   ├───────────────────────────────────────────────────┤
        │                                                   │
        │            ┌─────────────────────┐      ┌──────┐  │
y=380   │            │  FACE ZONE          │      │RIGHT │  │
        │            │  eyes y 520-760     │      │RAIL  │  │
        │            │  tilak above eyes,  │      │icons │  │
y=950   │            │  clear of top UI    │      │      │  │
        │            └─────────────────────┘      └──────┘  │
        │   BODY / PALMS / ACTION (950-1330)                │
y=1330  ├───────────────────────────────────────────────────┤
        │   SUBTITLE ZONE (1330-1540) — Devanagari, centred │
y=1540  ├───────────────────────────────────────────────────┤
        │ BOTTOM UI ZONE (1540-1920) — caption/CTA/progress │
y=1920  └───────────────────────────────────────────────────┘
        Left margin 60px · right content margin 160px · centre x=540
```

Face placement per shot: Shot 2 eyes ~y600 · Shot 3 eyes ~y560, palms
y950–1200 · Shot 4 eyes ~y620, chin above y1150 · Shot 5 eyes ~y520
(full figure below, poster-crop safe).

## 7. Lighting diagram (top-down, all Hanuman shots)

```
                    CAVE / MIST BACKGROUND
              blue-grey dawn fill #4A5A63 / #8A9BA3
        ┌─────────────────────────────────────────┐
        │   stone door / cave mouth               │
        │        ┌──────────┐                     │
        │        │ HANUMAN  │  eyeline → off-cam  │
        │        └──────────┘     right (3,4)     │
        │       ╱            ╲                    │
        │  KEY ╱              ╲ FILL (weak)       │
        │ torch practical      dawn/mist bounce   │
        │ #D98A2B, camera-     #4A5A63, no hard   │
        │ left, eye level      shadow fill        │
        │                                         │
        │            ┌──────────┐                 │
        │            │  CAMERA  │  locked / slow  │
        │            └──────────┘  push only      │
        └─────────────────────────────────────────┘
   Key: torch left, warm, flickers gently — tilak/rudraksha catch it.
   Fill: blue-grey mist/dawn, 2-3 stops under key. Rim: dawn behind
   subject on dreadlocks/shoulders (esp. Shot 5). No frontal flash,
   no beauty light, no second warm source.
```

## 8. Palette swatches (check grade against these)

```
██ #0B0D0E cave black      ██ #2E3A42 blue-grey shadow
██ #4A5A63 blue-grey mid   ██ #8A9BA3 mist pale
██ #3B3733 wet stone       ██ #3A2A20 fur dark brown
██ #5C4033 rudraksha       ██ #7A2E28 worn red dhoti
██ #EDE6D6 tilak white     ██ #9E2B25 tilak red centre
██ #B8B2A8 ash             ██ #D98A2B torch amber
██ #F2B14E flame core      ██ #C9A86A muted card gold (card only)
██ #F2EFE9 subtitle white
```
Grade check: pause any frame — environment should read blue-grey, only
torch-lit areas warm, dhoti faded red (not crimson), gold absent from
character. If in doubt, desaturate 10% and re-check.

## 9. Sign-off block (copy per clip into generation log)

```text
Shot ___  Take ___  Date _______  Tool/mode _______________
References attached: ______________________________________
Seed/settings: ____________  Duration generated: ______s
Invariants §1 pass? Y/N   Hard fails §2? none / list: _______
Drift notes: ______________________________________________
Verdict: APPROVED / REJECTED — reason: ____________________
Next action: ______________________________________________
```

*End of CONSISTENCY-CHECKLIST.md*

## 10. Actual files on disk (verified at write time)

Storyboard (`storyboard/`): `shot-1-door.webp`, `shot-2-reveal.webp`,
`shot-3-kneeling.webp`, `shot-4-closeup.webp`, `shot-5-poster.webp`,
`shot-6-endcard.webp`.
Helper sheets (`helper-sheets/`): `character-turnaround.webp`,
`details-breakdown.webp`, `environment-kishkindha-door.webp`,
`environment-poster-location.webp`, `face-expressions.webp`,
`lighting-reference.webp`.
Use environment sheets for Shots 1/5 place reference, face-expressions +
details-breakdown for Shots 2/4 identity detail, turnaround for
full-figure/tail/dhoti continuity in Shots 3/5, lighting-reference for
torch-left / blue-grey palette in all shots.
