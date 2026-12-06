[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/c/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/ChristaNavisa/news-image-20261205-v7/rank.svg)](https://make.fun/c/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/ChristaNavisa/news-image-20261205-v7/reward.svg)](https://make.fun/c/news-image-20261205)

# Saturday 5 December 2026 front page: 40 dated stories in one image

A one-page illustrated front page summing up the world's news of
Saturday 5 December 2026: 3 lead stories, 10 pictured stories, 27 more
listed, a world map with pins, a UTC timeline, and a date-check footer.

## Why this design

- Leads are only 5 December news. Every 4 December item (Fujian tunnel
  fire, Bolton sentence, Billie Holiday pardon, Tunisia boat, Plateau
  attacks, Gaza meningitis briefing, TSMC groundbreaking, Bitcoin low)
  sits in a labelled DATE CHECK footer with its correct date, never as
  5 December news.
- 40 verified 5 December stories, each with a visible source tag
  (Reuters, AP, CNSA, FIA, MI6, WHO, UN News).
- Readable at small size: lead headlines at large scale, a numbers
  strip, a UTC timeline, and a map with labelled pins.
- Every fact was checked against the live web on 6 December 2026;
  nothing in the image comes from memory alone.

## How it works

`main.py` is a stdlib-only renderer: a 6x8 bitmap font designed for
this entry, a canvas, and a PNG encoder built from `struct` and `zlib`.
It draws the whole front page and writes `entry.png` to
`$MAKEFUN_OUTPUT_DIR`. No network, no files read, no time, no
randomness: the same bytes on every run.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```
