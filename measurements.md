# Measurements from the real drawings (checked, exact)

All numbers are pixels in the cleaned drawing canvas given.
x, y = top-left corner of the drawn eye. Skin RGB is sampled from the
drawing; the failed supplied patch colour is in brackets.

| Person / drawing | Canvas | Left eye x,y,w,h | Right eye x,y,w,h | Mouth centre | Drawn mouth line x from-to | Skin RGB |
|---|---|---|---|---|---|---|
| red-suit man, glove raised | 1190x2215 | 604,423,218,222 | 822,439,168,214 | 780,748 | 700-860 | 254,212,148 |
| red-suit man, one arm | 892x2212 | 307,420,215,218 | 524,436,164,214 | 483,752 | 405-560 | 254,212,148 |
| wizard man, arms down | 1044x2136 | 340,360,177,266 | 521,360,179,266 | 518,716 | 480-555 | 254,207,151 |
| wizard man, one finger | 1064x2138 | 342,360,177,268 | 522,360,179,268 | 520,722 | 485-556 | 254,207,151 |
| purple man | 1412x1958 | 484,208,150,144 | 637,205,150,147 | 638,425 | 545-730 | 158,100,172 |
| friend | 958x1722 | 400,244,146,188 | 550,244,145,188 | 550,505 | 505-596 | 149,87,55 |

Notes:
- Red-suit man head is turned: his two eyes have DIFFERENT sizes. A
  symmetrical eye pair is wrong for him.
- Purple man: his brow cuts the top of his eyes flat; angry look must
  remain, brow never covered. His mouth is BIG (line 545-730 = 185px wide
  on a 1412 canvas); earlier shapes were too small for it.
- Wizard man mouth line is narrow (480-555) inside a beard gap; mouth
  shapes must stay inside the beard gap, not cover moustache/beard edge.
- Style: tall vertical white oval eyes touching at centre, tiny black dot
  pupils, no iris, thin light-brown brows high above, tiny nose/mouth.
