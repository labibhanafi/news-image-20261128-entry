# news-image-20261128 — The World in One Day

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/labibhanafi/news-image-20261128-entry/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/labibhanafi/news-image-20261128-entry/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the [make.fun](https://make.fun/r/3t7y0djc) competition
**news-image-20261128** — *Sum up 28 November's world news in one image*
($100 prize pool, top 50 paid).

## The image

A newspaper front page for **Saturday, 28 November 2026**: **48 stories across
8 regions**, hero-led layout (masthead + lead band + three dense columns),
legible at ~300 px.

- **Lead:** blast beside a school in Kunar, Afghanistan kills 10 and wounds
  110, most of them children (verified: AP via NPR + CNN).
- Every story happened or was first reported on 28 November 2026 and was
  verified against live reporting during the build (see `VERIFICATION.md`).

## The program

`main.py` (Python 3, standard library only) draws the front page with a
hand-built 5x7 bitmap font — no Pillow, no network, no external files — and
writes `entry.png` (1024×1024, 575,424 bytes) deterministically: two runs
produce byte-identical files (sha256
`69f1f23b8f61413eeb206a3edbc428201fbe3050446a9018816c8be935f2843e`).

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py   # writes out/entry.png
```

## Licence

MIT — see `LICENSE`.
