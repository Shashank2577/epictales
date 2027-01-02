# Risk list
|Risk|Likelihood|Mitigation / fallback|
|Face drift Hanuman|High|ingredients+first frame, 1.8s trim, test clip gate, stills+push fallback|
|Crowd/army morphing|High|wide shot, dust/haze, short trim, stills+parallax fallback|
|Hands/palms joined deform|Medium|medium not close, trim, stills fallback shot5/15|
|Fire tail / flying physics|Medium|stylised, short trim, poster still fallback|
|Water/river artifacts|Medium|push-in only, no interaction|
|Flat grey grade from model|High|grade in edit: gold highlights, teal shadows, contrast, bloom, grain|
|Slow motion feel|High|generate action verbs, trim to peak 1.2-2s, cut on drum hits, speed ramp in edit|
|Voice assigned to character|—|eliminated: no audio prompting, music/edit track only|
|Text garbling|—|eliminated: titles in edit only|
|Reference watermark/play overlay in ingredients|Medium|crop clean areas, use canonical/storyboard as primary, ref only for world|
|Portrait crop losing scale|Medium|compose wide, centre safe crop, check 9:16 frame before generation|
|Credit waste retries|Medium|hard cap 16, 1 retry/shot, gates G0-G3|
Fallback reel: 100% stills+edit motion version of animatic-v2 with
real music/chant + grade is publishable if generation fails gates.
