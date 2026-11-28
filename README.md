# PNG Squeeze — smallest lossless PNGs for 1280×720 screenshots

[![png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/c/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/akeww05/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/c/png-squeeze-01-run-20261127/leaderboard)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/akeww05/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/c/png-squeeze-01-run-20261127/leaderboard)

One Node 22 program (`main.ts`, built-ins only, no network, no clock) that
rewrites each 1280×720 RGBA screenshot as the smallest lossless PNG it can:
every pixel's red, green, blue and alpha decode back exactly, including a
fully transparent pixel's colour.

## How it works

1. **Decode** the stored input PNG to RGBA with a small own decoder.
2. **Try lossless forms** of the same pixels: palette (colour type 3) in
   count, luminance and first-seen order when the image has at most 256
   colours; grey (0) or grey+alpha (4) when every pixel is grey; RGB (2) or
   RGBA (6) otherwise; and a tRNS key instead of an alpha channel when a
   single transparent value allows it.
3. **Screen filters** for every form — fixed 0/1/2/4, per-row minimum-sum,
   fewest-pairs, and per-row brute force (each filter weighed by a small
   zlib stream after the previous 32 KiB) — with zlib level 6, keeping the
   two best screened streams.
4. **Compress** those two streams with an own zopfli-style DEFLATE:
   hash-chain lazy matching (a match at the next byte wins over the current
   one when it is longer), deep chains (16,384 for small streams, 8,192 for
   large ones, plus a 16,384 retry for the screened winner when it is close),
   length-limited Huffman codes, and the smaller of a dynamic- or a
   fixed-Huffman block. A zlib level-9 stream of the winning data — and each
   candidate's level-6 stream — are kept as safety nets; the smallest whole
   file wins.
5. **Write** a PNG holding only IHDR / PLTE / tRNS / IDAT / IEND, bit depth
   8, non-interlaced.

Everything is deterministic: fixed chain limits by stream size, no wall
clock, no randomness, no environment-dependent choices, so two runs write
byte-identical files.

Run it locally:

```
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Local grade (practice set, kit scorer)

| instance | theme | bytes | scale | points |
|----------|-------|------:|------:|-------:|
| i001 | flat  | 12,191 | 13,547 | 733.379 |
| i002 | rich  | 50,727 | 55,063 | 719.160 |
| i003 | alpha | 107,626 | 107,892 | 668.310 |
| i004 | grey  | 106,050 | 110,521 | 693.634 |
| i005 | flat  | 16,415 | 18,669 | 747.143 |
| i006 | rich  | 182,570 | 185,295 | 676.470 |
| i007 | alpha | 60,388 | 64,285 | 707.077 |
| i008 | grey  | 24,745 | 26,807 | 717.938 |

**Score 707,889 / 1,000,000, all 8 instances answered.** For comparison on
the same practice set: the scale compressor scores 666,661 and the house
baseline (fixed-paeth 1.0.0) scores 420,399 — this entry beats both. It is
below the ~760–790 level the competition notes for its own zopfli-style
reference; the gap is concentrated in the rich/alpha instances (i003, i006),
where the reference's full optimal parsing still wins over lazy matching.

## What was measured while building it

- A cost-table lazy matcher (defer only when the literal plus the next
  match is cheaper) **lost 2–3%** against plain lazy matching (defer
  whenever the next match is longer), so the parse uses no cost model.
- Cutting the hash-chain search short after a 32-byte match **lost up to
  5%** — the best matches sit deep in the chains, a row-stride away — so
  there is no good-match shortcut; the chain limit is the only cap.
- Chain limits were swept 128 → 16,384: 16,384 still gains on small
  streams, 8,192 is the practical limit for large ones in the wall budget.
- The level-6 screen ranking and the own-DEFLATE ranking disagree once on
  the practice set (i003's brute-force data, where plain zlib level 6 wins
  outright), which is why the two best screened streams are tried and the
  zlib streams are kept as fallbacks.
- Block splitting and extra Huffman-refinement passes were tried in a
  prototype and made no measurable difference, so the entry emits one
  block per stream.

## Verification

- Kit scorer on the practice set: score 707,889, passed 1, answered 8/8.
- Every output decodes with the kit's own checker decoder and matches the
  input pixel-for-pixel in all four channels (verified independently).
- Two runs on the practice set produce byte-identical outputs for all 8
  instances.
- Whole-set runtime ~32 s locally (limit 60 s); repository ~69 KB
  (limit 1 MiB); every output is under 4 MiB, bit depth 8,
  non-interlaced, colour types 3/2/6/0 only, chunks only
  IHDR/PLTE/tRNS/IDAT/IEND.
