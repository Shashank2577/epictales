# Generation plan — NO credits spent yet. Gates before spend.
## Strategy
Generate ONLY shots that need motion; stills+edit motion (zoom/pan/
parallax, haze overlay, grade) for title/army/poster/end shots.
Continuity = unified gold/teal grade + same world palette + cuts on
music, NOT same-take continuity. Each generated clip 4-6s, trimmed to
1.2-2.2s best segment — drift has no time to show.
Voice: none in model. Music/chant licensed/stock or commissioned,
laid in edit. Optional narrator recorded/TTS separately, mixed in
edit, never prompted into video model, Hanuman mouth closed always.

## Per-shot plan (Flow/Veo primary, Muse fallback)
Master prompt block: "Photoreal cinematic, antique gold key light vs
deep teal-charcoal shadows, protected blacks, volumetric haze, embers,
rim light on fur, carved stone Kishkindha, dawn mist, no modern
objects, no text, no watermark, no cartoon, no shiny plastic gold."
Identity block (Hanuman shots): "same face/fur/tilak/rudraksha/red
dhoti/tail as ingredient HANUMAN-CANONICAL, eyes open, mouth closed,
no crown."
|Shot|Method|Ingredients|Gen dur|Drift risk|
|0 title|edit only|—|0|none|
|1 army wide|Flow frames-to-video|ref 01 + thumbnail|6s|medium: crowd morph, trim 1.6s|
|2 gateway|stills+zoom OR Flow|ref 03|0-4s|low|
|3 group rocks|Flow|ref 12|4s|medium|
|4 spotted king|Flow|ref 02|4s|low-medium face|
|5 praying river|Flow frames|ref 10 + hanuman|6s|medium water/hands|
|6 elder close|stills+push|ref 04|0|none|
|7 embrace|stills+pan|ref 05|0|none|
|8 Hanuman reveal|Flow frames+ingredients|hanuman panel1 + canonical|6s|HIGH face — test clip|
|9 fire tail|Flow|hanuman panel3|6s|medium fire/tail|
|10 army reprise|reuse shot1 other trim|—|0|none|
|11 Sugriv|Flow or stills|sugriv|4s|medium|
|12 Angad|Flow|angad|4s|medium action|
|13 Jambavan|stills+push|jambavan|0|none|
|14 flying mountain|Flow|hanuman panel4|6s|medium-high|
|15 kneeling|stills+push|storyboard3|0|none|
|16 poster|stills+pull|storyboard5|0|none|
|17 end card|edit only|—|0|none|
Muse video: same prompts/ingredients where Flow unavailable; expect
softer detail/slower motion — compensate faster trim + stronger grade.
Do NOT ask either model for dialogue, narration, lip-sync, or text.

## Credit estimate (planning, verify current pricing before spend)
Generated clips needed: 8 (shots 1,3,4,5,8,9,12,14) + optional 2,11.
At 4-6s each: ~40-52s generated, ~13s used. Budget: 1 test clip
(shot 8) first; if pass, 7 more; allow max 1 retry per shot.
Hard cap: 16 clip generations total. Stills/edit shots: 0 credits.
Music: stock/license cost separate, decide before edit.

## Gates
G0 Alex approves animatic-v2 pacing/concept (this package). No spend before.
G1 ONE test clip: Shot 8 Hanuman reveal in Flow. Checklist: face =
canonical, eyes open, mouth closed, gold/teal contrast, motion speed
usable in 1.8s trim, no morphing hands/tail. FAIL = stop, reassess,
no batch generation.
G2 Alex approves test clip. Then generate remaining 7, one by one,
stop on drift, max 1 retry each.
G3 Edit assembly with music/chant + grade; Alex approves before export.
