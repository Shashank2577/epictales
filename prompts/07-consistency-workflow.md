# Consistency Workflow (inference-labelled, render-first)

1. Lock character reference stills and location wides from the sheets in this package.
2. Reuse seed / character-reference / style-reference features where the chosen tool supports them; record seed + prompt per approved still in `production/shot-tracker.csv`.
3. Generate keyframe stills for every shot; Alex approves the preview (stills + script + voices) **before** video generation limit is spent.
4. Animate short clips from approved stills only, one motion beat per clip.
5. Reject morphing faces/jewellery/architecture; regenerate the still, not just the clip.
6. Unified grade: gold highlights, teal shadows, bloom on practicals, grain; titles last.
7. QA against reference scenes (see `production/qa-checklist.md`) before sharing anywhere.

Exact tools used by @epicsanatantales are unknown; this workflow is our reconstruction, not their confirmed pipeline.
