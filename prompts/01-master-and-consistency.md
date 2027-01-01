# Master Style + Consistency

## Master style prompt (append to every image prompt)
```text
photorealistic cinematic dark-fantasy Ramayana, ancient India, monumental stone and gold architecture, tactile skin fur ash cloth and metal textures, chiaroscuro lighting with motivated firelight or sunrise, volumetric mist and smoke, rim light, shallow depth of field, rich blacks, film grain, epic trailer composition, vertical 9:16
```

## Master negative prompt
```text
cartoon, anime, flat illustration, video game render, plastic skin, deformed hands, extra fingers, extra arms, merged faces, changing costume, modern clothing, modern objects, English text, watermark, logo, blurry, low detail, gore
```

## Kishkindha grade add-on
```text
sunrise gold and river teal palette, god rays through mist, wet reflections, devotional calm
```
## Lanka grade add-on
```text
night blue-black and torch orange palette, smoke haze, marble fire reflections, dread and grandeur
```

## Consistency / character-reference instructions
1. Attach the locked character sheet image as character reference in every shot
   featuring that character (Hanuman: assets/hanuman-sheet-v2.webp;
   Ravan: assets/ravan-sheet-v2.webp). Use the tool's character-reference /
   image-reference / seed features where available; keep seed fixed per character.
2. Paste the character's consistency token verbatim (see characters/*.md).
   Do not paraphrase tokens between shots — identical wording = stable identity.
3. One character focus per keyframe where possible; crowds/guards stay blurred
   or in ranks so faces don't compete.
4. Fix identity in stills. If a still's face/costume is wrong, regenerate the
   still (cheap) — never try to fix identity in video.
5. Keep palette hexes in prompts for colour-critical elements (dhoti, silk, gold).
6. Upscale approved stills before animation; grade all shots together at edit.
