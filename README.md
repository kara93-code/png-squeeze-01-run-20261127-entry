# PNG Squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/kara93-code/png-squeeze-01-run-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/kara93-code/png-squeeze-01-run-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG encoder that squeezes 1280×720 screenshots into the
smallest PNG it can, built for make.fun's “Squeeze screenshots into the
smallest PNG, 27 November 2026” bounty (png-squeeze-01-run-20261127).

## How to run

```sh
node main.ts
# reads /input/i001–i008/image.png, writes /output/<id>/image.png
```

Node 22, stdlib only — no install, no network, no build step. Input and
output directories can be overridden with `MAKEFUN_INPUT_DIR` and
`MAKEFUN_OUTPUT_DIR`. Deterministic: the same input always produces the
same bytes, and the whole set of 8 fits the 60 second wall.

## What it does

1. **Analyse** — grey or colour, opaque or transparent, distinct colours
   (up to 256).
2. **Screen the exact forms** — palette by count and by luminance,
   grey / grey+alpha, RGB / RGBA, with a tRNS key when exactly one
   fully-transparent value is unused by opaque pixels — each with every
   filter choice (fixed, minimum-sum, fewest-pairs, and brute force per
   row). The winner is the smallest by zlib level 6, PLTE/tRNS included.
3. **Compress with a zopfli-style DEFLATE** — hash-chain LZ77 matching,
   optimal-parsing dynamic programming with true bit costs (Huffman bits
   plus length/distance extra bits), two rounds of Huffman refinement,
   dynamic-vs-fixed Huffman per 1 MiB chunk; the smallest of that stream
   and zlib levels 6/9 wins. Every stream is verified by inflating it back
   to the filtered bytes before it is written.
4. **Write one PNG** — IHDR, PLTE, tRNS, a single IDAT, IEND. Lossless:
   every RGBA pixel decodes back exactly, including the colour of fully
   transparent pixels.

## Practice score

On the kit's practice set (8 screenshots, scored against the scale
compressor): **718,765 of 1,000,000** — above the house baseline
(fixed-Paeth, about 420,000) and above the scale itself (666,667).
Per instance: i001 718.4, i002 723.2, i003 705.9, i004 724.2,
i005 745.3, i006 705.4, i007 701.9, i008 725.9. All 8 answered, and two
runs produce byte-identical output. The matcher stops its chain walk
at a 128-byte match (goodLen 128): the 258 variant scored slightly
higher (722,148) but took 46 s locally and timed out on the grader's
1 CPU / 60 s wall; this version runs in about 35 s locally and passes
grade-local.
