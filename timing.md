# Timing summary (already verified against voices, keep unchanged)

24 fps. Only the speaking person's mouth moves; listener mouth closed.
Mouth shapes used: closed (drawn mouth), small-open, round-o, wide-open.
Blink: eyes closed 3 frames every 2.5-4 s, staggered per person, never
two people blinking on the same frame. Pupils look toward the other
person; small eye movement when attention shifts.

Dialogue lines needing mouth shapes:
- Chunk 11: wizard man line start 0.30s dur 3.41s; purple man start
  9.83s dur 2.13s; red-suit man start 12.32s dur 1.66s.
- Chunk 15: red-suit man two lines (starts 2.97s, 11.39s); a suit voice
  has no face.
- Chunk 16: red-suit man line start 1.77s.
- Chunk 19: friend three lines + red-suit man two lines alternating,
  0.30-8.23s.
- Chunks 9,10,12,13,14,17,18: narrator only, no mouth movement, blink
  and pupil direction only.

Frame-by-frame shape lists exist and match voices within 1-2 frames;
your code only needs to produce the corrected shapes, not retime lines.
