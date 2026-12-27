# 0 errors. 1 bite.

```
> blood build
compiling vampire...
0 errors. 1 bite.
```

![She dances on the moon, the music stops, the moon gets bitten](pictures/one-bite.gif)

Her name is Luna. She leaned on a terminal, somebody typed `blood build`, and the answer started to drip.

It's a film of 20 seconds, 1920 x 1080, 60 pictures a second, with sound. Every pixel and every sound in it is computed by the
program in `bite/`, written in [Blood](https://github.com/anomalyco/blood) with nothing but `std`. The drops that fall out of the
terminal land on a floor, the floor is a drum machine, and the same floor curls up into a moon.

![compiling vampire...](pictures/compiling.jpg)

## Wake her up

You need **Blood 0.0.24** (`package.blood` pins it), clang 16 or newer with lld, and ffmpeg for the last step. A 64-bit x86 processor
with AVX2. Start in this folder:

```sh
cd bite && blood check && blood build -o ../vampire && cd ..
mkdir -p out
./vampire sound out/sound.wav
./vampire pictures art 0 1200 1 | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 1920x1080 -r 60 -i - -i out/sound.wav \
  -vf scale=out_color_matrix=bt709:out_range=tv -c:v libx264 -crf 15 -pix_fmt yuv420p \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 -color_range tv \
  -c:a aac -b:a 256k -shortest -movflags +faststart out/film.mp4
```

`BLOOD_THREADS=2` in front of `./vampire` sets the number of threads. Only want one picture? This is number 510, the big kick:

```sh
./vampire pictures art 510 511 1 | ffmpeg -y -f rawvideo -pix_fmt rgb24 -s 1920x1080 -i - out/510.png
```

**No clang where Blood lives?** That was our case, so this is the way we built it ourselves. Blood writes LLVM IR, any computer with
clang turns it into the program:

```sh
cd bite && blood build --emit ir -o ../ir && cd ..
for f in ir/*.ll; do clang -O3 -march=x86-64-v3 -ffp-contract=off -Wno-override-module -c "$f" -o "${f%.ll}.o"; done
clang -fuse-ld=lld ir/*.o -lm -lpthread -o vampire
```

The first way is the one Blood documents. We haven't run it on this film ourselves.

**Did you get the same film?** `CHECKSUMS` has ours, for every tenth picture and for the sound:

```sh
./vampire pictures art 0 1200 10 | sha256sum
sha256sum out/sound.wav
```

One thread or two, the bytes are the same. Sine and friends come from your system's maths library, so another system may round a
last digit differently. Then the sums differ and the film still looks the same.

![The floor is a drum machine](pictures/floor.jpg)

## Which file does what

| file | what it does |
|---|---|
| `bite/score.blood` | The score, one small table. **Picture and sound both read it**, so a drop lands exactly when its drum is hit. Nothing was synchronised by hand. Start here. |
| `bite/scenes.blood` | Terminal, drum floor, moon, rain, the dance, the bite. The floor and the moon are one ball: its radius shrinks from 500 to 6 and you see it curl. |
| `bite/canvas.blood` | Pixels. The blood is a distance field; drops that come close run together. Then glow and grain. |
| `bite/letters.blood` | Our own 5 x 7 letters, typed in as numbers. |
| `bite/sound.blood` | Typing, drips, kick, snare, hats, bell, bass, a stone room, one bite. No samples. It writes the WAV itself. |
| `bite/main.blood` | Command line and threads. |
| `art/*.raw` | Luna's drawings as plain bytes, because `std` has no image reader. Layout in `art/LICENSE.md`. |

The four rows of the drum machine are called KICK, BITE, HISS and FANG. Move a number in `score.blood` and both the drop and the drum
move. That's the best way to play with it.

![She leaves the moon](pictures/jump.jpg)

## Numbers

Measured on an AMD EPYC 9354P server, held to 2 processors, Blood 0.0.24, only the computing and not the writing:

| what | time |
|---|---|
| all 1,200 pictures, 2 threads | 139 to 147 s (three runs) |
| 120 pictures (every tenth), 1 thread | 26 to 27 s (four runs) |
| the same 120, 2 threads | 13 to 22 s (four runs), the same bytes |
| the whole sound, 1 thread | 0.27 to 0.28 s |

The machine had other work to do as well, that is where the spread comes from.

1,511 lines of Blood. `blood check` passes, `blood lint` has 0 findings, and the one test (letters the right way round) passes with
`blood test --engine vm`.

## What was nice in Blood

- Threads took one line: `par_map_dynamic(batch, 1) { i => picture(art, i) }`. Up to 1.9 times as fast on 2, identical output.
- Overflow and bounds checks stayed on for the whole render. Nothing tripped.
- Five of the first six files passed the checker on the first try. The one refusal said what was wrong and what to write instead.
- `match` on characters with `[u8; 9]` arms turns a font into a table you can read.

## What was hard

- Without clang only checks, IR and tests with `--engine vm` work. A bundled linker would open the door to more people.
- `--emit ir -o` writes a folder of pieces. In the parts of the guide we read, nothing says how to link them. The recipe above worked.
- A small helper that captures two local numbers can't be kept in a `let`. It had to become a function with more arguments.
- Graphics code fills up with `.to_f32()` and `.to_f64()`. Safe, but formulas get long.
- There is no formatter yet in 0.0.24 (`blood fmt` says so itself), so the layout is by hand.

## What isn't Blood

- **The character art is AI-made and animated by us.** The program cuts, sizes, lights and places the drawings. It doesn't draw her.
- **The code was written with Claude**, Anthropic's AI, from the guide that ships with Blood.
- **ffmpeg packs the mp4.** The program hands over raw pictures and a finished WAV.

## Licence

The code is MIT: take it, change it, sell it, keep the notice.
Luna's pictures (`art/` and `pictures/`) are not: all rights reserved, you may use them only to build and show this film.

Luna is Member No. 1 of TritoneFecta.
