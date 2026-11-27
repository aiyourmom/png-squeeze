# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/aiyourmom/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/aiyourmom/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Lossless PNG recompressor: palette/grey/RGB/RGBA forms, per-row filter search (fixed, minsum, pairs, brute-force), zlib level 9 over three option combos. Practice-set score 705,542, total 557,425 bytes.

Squeeze screenshots into the smallest PNG, losslessly. The program reads each 1280×720 RGBA screenshot from `/input/<id>/image.png` and writes a smaller, pixel-identical PNG to `/output/<id>/image.png`. Every pixel's R, G, B and A decode exactly, including a fully transparent pixel's colour.

## How it works

For each screenshot the program searches the lossless space and keeps the smallest PNG:

- **Forms.** Decode to RGBA, then try every form that can hold the pixels exactly: palette (colour type 3, at most 256 colours, in count order and luminance order), grey (type 0), grey+alpha (type 4), RGB (type 2) and RGBA (type 6). A transparent colour is reduced to a single tRNS key where possible.
- **Filters.** For each form, try per-row PNG filters: fixed 0/1/2/4, `minsum` (smallest sum of absolute filtered bytes), `pairs` (fewest distinct byte pairs) and `brute` (each row tried with all five filters and kept by actual deflate size against the previous 32 KiB of context).
- **Deflate.** Each filtered stream is encoded with zlib level 9 under three option combos — memLevel 8 + default, memLevel 8 + filtered, memLevel 9 + default — and the smallest wins. memLevel 9 can be worse than 8 on alpha/RGBA data, so both are tried.
- **Output.** The winning form is written as a standard PNG (IHDR, PLTE, tRNS, IDAT, IEND only, bit depth 8, not interlaced, one zlib stream).

Everything is deterministic: fixed search order, no wall clock, no randomness, no environment reads. Two runs write byte-identical files. Standard library only (`node:zlib`, `node:fs`, `node:path`); no native addons, no network.

## Measured results (kit practice set, i001–i008)

| instance | theme | form / filter | bytes | scale | points |
| --- | --- | --- | --- | --- | --- |
| i001 | flat | palette / fixed 0 | 12,496 | 13,547 | 718.4 |
| i002 | rich | RGB / fixed 0 | 51,852 | 55,063 | 705.5 |
| i003 | alpha | RGBA / pairs | 106,527 | 107,892 | 675.1 |
| i004 | grey | grey / brute | 105,605 | 110,521 | 696.3 |
| i005 | flat | palette / fixed 0 | 16,552 | 18,669 | 742.3 |
| i006 | rich | RGB / pairs | 178,606 | 185,295 | 690.7 |
| i007 | alpha | RGBA / fixed 0 | 60,890 | 64,285 | 701.9 |
| i008 | grey | grey / fixed 0 | 24,897 | 26,807 | 714.2 |

Total 557,425 bytes against the house scale total of 582,079; **score 705,542**. The house fixed-paeth baseline scores 420,399 on the same set. One run takes ~36 s for the whole set of 8 (limit 60 s).

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png`, creating each `/output/<id>/` directory itself. Requires Node 22.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9sg7hwxd&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
