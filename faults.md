# Faults to fix (from the check of the first shape set)

First set was placed exactly as its README said (mouth 0.55 x head width,
eyes 0.72 x head width, centred on drawn mouth/eyes). All files decoded,
timing matched voices. Shapes failed:

1. Looking eyes (left/centre/right), all four: too small; drawn eyes stay
   visible around them, so there are four eyes. Drawn eyes are not two
   equal upright ovals on every person.
2. Red-suit man eyes: head turned, eyes different sizes; symmetrical pair
   wrong.
3. Purple man eyes: supplied ovals cover the brow, angry look lost. Brow
   cuts top of eyes flat; keep that.
4. Blink, all four: does not cover drawn eyes, white visible around it,
   dark blurred edge, reads as a sleeping mask. Wrong skin tone (see
   measurements). No blurred patch; closed lids in the drawing's own skin,
   brows unchanged.
5. Wide-open mouth, all four: white teeth bar sticks out above the lip
   line; no upper lip. Teeth must be inside the lips.
6. Wide-open, red-suit man + wizard man: too high for the beard gap,
   covers moustache edge and small beard under lip. Stay inside beard gap.
7. Small-open and round-O, all four: narrower than the drawn mouth line,
   drawn mouth shows left and right. Must fully cover the drawn line.
8. Closed mouth, all four: second thicker straight line under the drawn
   one, two mouths. Closed shape is NOT needed; drawing already has it.
9. Teeth mouth shape: not used by timing; drop it.
10. Purple man mouth is big; size every mouth shape to his measured big
    mouth, no small shape floating inside.

Best form requested by the checker: whole face area redrawn on the
original drawing, same canvas, same position, nothing scaled or guessed:
same drawn eye shape with pupils moved left/centre/right; blink = same
face, closed lids, own skin, brows unchanged; mouths small-open, round-O,
wide-open with drawn closed mouth gone, teeth inside lips, inside beard
gap. Where full-face redraw is not possible from code alone, generate
overlays sized exactly to the measurements so placement needs no guessing,
and state the exact anchor maths.
