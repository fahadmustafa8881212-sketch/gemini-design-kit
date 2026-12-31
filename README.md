# Design kit: mouth and eye shapes for flat cartoon faces

We make a flat paper-cutout cartoon video. Four drawn people speak dialogue
lines, and their mouths must move in sync with recorded voices, eyes must
blink and look toward the other person. People are described only:
purple man, red-suit man, wizard man, friend.

A first set of mouth/eye overlay shapes was made and checked on the real
drawings. It FAILED the check. Your job: write Python code (Pillow) and/or
SVG that generates corrected transparent PNG overlays to the exact
measurements in `measurements.md`, fixing every fault in `faults.md`.
Timing rules are in `timing.md`.

Deliverable from you: complete runnable code in one answer, plus a short
placement spec (overlay size and anchor per person). We run the code,
quality-check the pictures zoomed full-size, and place them into shots.
Do not invent new faces, hairstyles or outfits. Match the measured drawn
eye/mouth shapes exactly. No names are used for these people; keep it that
way.
