# Luna's pictures

Copyright (c) 2026 TritoneFecta. All rights reserved.

These files, the pictures in `../pictures/` and the character Luna are not under the MIT licence of the code. You may copy them
together with this repository and use them, unchanged, to build and show the film "0 errors. 1 bite.". Anything else needs our yes.

The drawings are AI-made and animated by us.

## How the bytes lie

Two bytes a pixel, row after row, no header: first how bright the ink is, then how much of the pixel is her (0 = nothing, 255 = all).

| file | drawings | size of one |
|---|---|---|
| `sway.raw` | 16 | 312 x 312 |
| `kick.raw` | 16 | 312 x 312 |
| `moves.raw` | 14 | 550 x 500 |
| `lean.raw` | 1 | 1210 x 1448 |

Want your own dancer in the film? Write files of the same sizes and start `vampire` with your folder instead of `art`.
