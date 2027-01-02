# CAMERA & LIGHTING HELPER · Darshan Hanuman

Per-shot framing diagrams (ASCII), lighting plots, palette, and the spec for
the two helper-sheet images to build in `helper-sheets/`. Use with
PRODUCTION.md §2/§6/§7 and CONSISTENCY-CHECKLIST.md §5–8.

> Canvas: 1080×1920 (9:16). Coordinates below are pixels on that canvas,
> origin top-left. Face zone y380–950 · subtitle zone y1330–1540 ·
> top UI 0–220 · bottom UI 1540–1920 · right rail x940–1080.

---

## 1. Global camera rules

- **Movement vocabulary (only these):** slow push-in, slow pull-back,
  locked-off. No pan, tilt, orbit, handheld shake, whip, drone move, or
  speed ramp in any shot. One main movement per clip.
- **Lens feel:** wide 28–35mm (Shots 1, 5) → 50mm (Shot 2) → 50–85mm
  (Shot 3) → 85mm (Shot 4). Shallow depth increases as we get closer;
  eyes always the sharpest point in Hanuman shots.
- **Height:** Shot 1 eye-level with door centre · Shot 2 eye-level with
  Hanuman · Shot 3 slightly high (looking down ~10–15° at kneeling figure,
  his gaze rises past camera-right) · Shot 4 eye-level close · Shot 5
  slightly low (figure grounded/monumental without superhero angle, ≤10°).
- **Composition:** subject centred or just left of centre (x≈480–540) so the
  right icon rail never covers face/hands. Torch/flame foreground at frame
  edge, never centre. Headroom: tilak below y=300, never cropped.

## 2. Global lighting rules

- **Key:** one torch practical, camera-left, roughly eye level, warm
  `#D98A2B`/`#F2B14E`, gentle natural flicker (±10% intensity, never strobe).
  It is a visible/practical source in Shots 1, 2, 5; just out of frame in 3, 4.
- **Fill:** blue-grey dawn/mist bounce `#4A5A63`, 2–3 stops under key, from
  camera-right/background. No frontal fill, no reflector beauty light.
- **Rim/back:** dawn through mist `#8A9BA3` behind subject, edge on
  dreadlocks/shoulders/fur. Strongest in Shot 5, subtle in 2–3.
- **Shadow:** deep blue-grey `#2E3A42` to cave black `#0B0D0E`; shadow side
  of face retains faint detail in close-up (Shot 4), never crushed to pure
  black on the muzzle.
- **Forbidden:** second warm source, coloured gels, lightning, divine rays,
  halo, studio softbox look, flash, saturated orange-teal grade.

## 3. Palette (locked — same in every diagram/grade)

| Swatch | Hex | Role |
|--------|-----|------|
| ██ | `#0B0D0E` | Cave black, end card, deepest shadow |
| ██ | `#2E3A42` | Blue-grey shadow, grade base |
| ██ | `#4A5A63` | Blue-grey mid, dawn ambient/fill |
| ██ | `#8A9BA3` | Mist pale, dawn behind figure |
| ██ | `#3B3733` | Wet stone / cave door |
| ██ | `#3A2A20` | Fur dark brown, matted |
| ██ | `#5C4033` | Rudraksha, matte |
| ██ | `#7A2E28` | Worn faded red dhoti |
| ██ | `#EDE6D6` | Tilak white |
| ██ | `#9E2B25` | Tilak red centre |
| ██ | `#B8B2A8` | Ash |
| ██ | `#D98A2B` | Torch amber key |
| ██ | `#F2B14E` | Flame core / catchlight warmth |
| ██ | `#C9A86A` | Muted flat gold — end-card text only |
| ██ | `#F2EFE9` | Subtitle white |

---

## 4. Shot 1 — The Door (0:00–0:04)

**Camera:** 28–35mm feel, deep focus, eye-level, slow push-in ~5% over 4s.
**Framing:** door centred x540, door top ~y420, door base ~y1350, torch
left at x≈180, y≈800. Mist foreground lower third, subtitle zone stays
readable over mist/stone (dark backing pill if mist is pale).

```
y=0    ┌────────────────────────────┐ TOP UI
y=220  ├────────────────────────────┤
       │      mist   ┌────────┐     │
       │           ╱ │ CARVED │ ╲   │
       │  torch   │  │  DOOR  │  │  │  door x 340-740
y=800  │  🔥→     │  │ closed │  │  │  torch x~180
       │  (flame) │  │        │  │  │
y=1350 │  ~ mist foreground ~~~~~~  │
       │  SUBTITLE ZONE 1330-1540   │
y=1540 ├────────────────────────────┤
       │ BOTTOM UI                  │
y=1920 └────────────────────────────┘
```
**Lighting plot (top-down):**
```
        cave wall / door ─────────────
                 [DOOR]
   torch 🔥        mist layers
   (key, left)  · · · · · · ·
              [CAMERA] → slow push-in
   Ambient: blue-grey dawn #4A5A63 · Key pool on stone #D98A2B
```

## 5. Shot 2 — Reveal (0:04–0:09) ★ hero

**Camera:** 50mm feel, locked-off, micro push-in final 2s. Eye-level.
**Framing:** medium shot, Hanuman centred-left x≈500, eyes ~y600, tilak
~y470, chest/rudraksha y850–1100, tail visible to one side against stone,
door edge frame-right. Face clear of right rail.

```
y=0    ┌────────────────────────────┐ TOP UI
y=220  ├────────────────────────────┤
       │        dreadlocks          │
y=470  │        [tilak U+red]       │ ┌────┐
y=600  │        eyes → camera       │ │rail│
       │        muzzle              │ └────┘
y=950  │        rudraksha / chest   │
       │   tail ~   dhoti   door│   │
y=1330 │  SUBTITLE: names           │
y=1540 ├────────────────────────────┤
       │ BOTTOM UI                  │
y=1920 └────────────────────────────┘
```
**Lighting plot:**
```
        mist / cave interior (rim #8A9BA3)
              [HANUMAN in doorway]
   torch 🔥 ╱        ╲ dawn fill #4A5A63 (weak, right)
   key left,          door edge right
   eye level
              [CAMERA locked]
   Key catches tilak + rudraksha · rim on dreadlocks/fur edge
```

## 6. Shot 3 — The Choice (0:09–0:15)

**Camera:** 50–85mm feel, slightly high angle (~10–15° down), slow push-in
only (no arc + push combined).
**Framing:** medium close, kneeling figure centre x≈510, eyes ~y560 looking
up/off-camera right, joined palms y950–1200 (above subtitles), knees/dhoti
base ~y1330. Eyeline exits frame right above the rail, not into it.

```
y=0    ┌────────────────────────────┐ TOP UI
y=220  ├────────────────────────────┤
       │        [tilak]   gaze ↗    │  eyeline to Ram
y=560  │        eyes (off-cam R)    │  off-camera right
       │        muzzle / ash        │
y=950  │        🙏 palms joined     │  y950-1200
       │        rudraksha / dhoti   │
y=1330 │  SUBTITLE                  │
y=1540 ├────────────────────────────┤
       │ BOTTOM UI                  │
y=1920 └────────────────────────────┘
```
**Lighting plot:**
```
        cave mouth mist behind (soft rim)
              [HANUMAN kneeling]  gaze →
   torch 🔥 ╱   (key left, softer/lower)
              ╲ dawn fill right #4A5A63
              [CAMERA slightly high, slow push]
   Ash highlights read · no shine on beads/cloth
```

## 7. Shot 4 — His Line (0:15–0:21)

**Camera:** 85mm feel, shallow depth, **completely locked-off**, eye-level.
**Framing:** close-up, face fills upper half, eyes ~y620, tilak ~y480,
chin/muzzle above y1150, shoulders bottom of face zone. Background mist
soft, no door detail competing. Nothing moves but mouth/breath/bow.

```
y=0    ┌────────────────────────────┐ TOP UI
y=220  ├────────────────────────────┤
       │      dreadlocks            │
y=480  │      [tilak U + red]       │
y=620  │      eyes → off-cam right  │  never into lens
       │      muzzle (speaking)     │
y=1150 │      chin / rudraksha top  │
       │      shoulders             │
y=1330 │  SUBTITLE: his line        │
y=1540 ├────────────────────────────┤
       │ BOTTOM UI                  │
y=1920 └────────────────────────────┘
```
**Lighting plot:**
```
        soft blue-grey mist background #2E3A42
              [HANUMAN close-up] gaze →
   torch 🔥 ╱  key left at eye level #D98A2B
              ╲ falloff to shadow right (detail kept)
              [CAMERA locked, 85mm feel]
   Catchlight in BOTH eyes · shadow side not crushed
```

## 8. Shot 5 — Poster Frame (0:21–0:26)

**Camera:** 35mm feel, slow pull-back 3s → locked hold 2s, slightly low.
**Framing:** wide full figure, eyes ~y520 (poster-crop safe), feet/base
~y1400, cave mouth arch framing figure, torch flame soft foreground at
left or right edge (x<160 or x>920, out of focus), mist/dawn behind.
Final held frame = thumbnail; check 4:5 (1080×1350) and 1:1 crops.

```
y=0    ┌────────────────────────────┐ TOP UI
y=220  ├────────────────────────────┤
       │   ╱ cave arch ╲   mist     │
y=520  │      [tilak] eyes          │  face readable
       │      full figure standing  │
       │      rudraksha / dhoti     │
       │   tail ~        ~ dawn rim │
y=1400 │      feet on stone         │
       │ 🔥 soft flame foreground   │  frame edge only
y=1540 ├────────────────────────────┤  (no subtitle)
       │ BOTTOM UI                  │
y=1920 └────────────────────────────┘
```
**Lighting plot:**
```
        dawn + mist BEHIND subject (rim/back #8A9BA3)
              [HANUMAN standing]
   torch 🔥 foreground edge (soft, warm bokeh)
              ╲ weak dawn fill on face (readable!)
              [CAMERA pull-back → lock]
   Not a silhouette: face detail + tilak must survive
```

## 9. Shot 6 — End Card (0:26–0:30, graphics)

**Camera/light:** none. Matte black `#0B0D0E`, flat muted gold `#C9A86A`.
```
y=0    ┌────────────────────────────┐
       │                            │
y=820  │       हनुमान · HANUMAN     │  Devanagari larger
       │          [sigil]           │  cave-arch + torch dot
y=1150 │                            │  line mark, flat gold
       │                            │
y=1920 └────────────────────────────┘
   All text/sigil inside y820-1150, centred x540.
   Fade in 0.5s · hold · fade out 0.5s. No metallic shine.
```

---

## 10. Helper-sheet images to build (`helper-sheets/`)

Build these two stills once (graphics/edit or image generation from this
spec), approve individually, then reuse as ingredients/references per
CONSISTENCY-CHECKLIST.md §5. Keep diagram lines/labels clean — and guard
against generations copying diagram lines into picture (if that happens,
drop the sheet and use words only).

### `helper-sheets/character-turnaround.webp (+ face-expressions.webp)` (1080×1920)
- 9:16 frame outline with zones labelled: TOP UI 0–220, FACE ZONE 380–950
  (eyes 520–760), SUBTITLE 1330–1540, BOTTOM UI 1540–1920, RIGHT RAIL
  x940–1080, centre line x540.
- Five small framing silhouettes: door wide / reveal medium / kneeling
  medium-close / close-up / poster wide, each with lens-feel label
  (35 / 50 / 50–85 / 85 / 35mm) and movement label (push / locked+micro-push /
  push / locked / pull-back+hold).
- Eyeline arrows: Shot 2 to camera; Shots 3–4 off-camera right.

### `helper-sheets/lighting-reference.webp` (1080×1920 or 1920×1080)
- Top-down lighting plot: subject centre, torch key camera-left, dawn fill
  right, mist rim behind, camera position; labels with hexes.
- Palette swatch row with hex labels (all 15 swatches, §3).
- Three mini grade references: door / reveal / poster mood frames in locked
  palette, labelled "desaturated blue-grey + torch warm only — no shiny gold".

**File naming:** exactly as above, lowercase-hyphen. Approved versions only
in `helper-sheets/`; rejects/drafts elsewhere or deleted, so no one attaches
a superseded helper by mistake.

## 11. Quick on-set (generation) checks

- [ ] Torch always camera-left; dawn/mist always blue-grey behind/right
- [ ] Face upper third every Hanuman shot; tilak never cropped/under UI
- [ ] One movement per clip; Shot 4 zero camera movement
- [ ] Subtitle zone kept clear in picture composition
- [ ] Palette pause-check: blue-grey world, warm only where torch hits,
      faded red dhoti, no gold on character
- [ ] Poster hold frame exported and crop-checked (9:16 / 4:5 / 1:1)

*End of CAMERA-LIGHTING-HELPER.md*
