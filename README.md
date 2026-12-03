# Thursday 3 December 2026 — The World in One Day

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/haidildariell/news-image-20261203-v3/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/haidildariell/news-image-20261203-v3/reward.svg)](https://make.fun/bounty/news-image-20261203)

[make.fun bounty: Sum up 3 December's world news in one image](https://make.fun/bounty/news-image-20261203)

One image that sums up the world's news of Thursday 3 December 2026: Kyiv counts
25 dead, Kim ends his Beijing visit, 224 feared dead off Mauritania, November
passes 2C of warming, and the Europa Clipper flies by Earth — 29 stories in all,
each one sourced and dated.

## How it works

`main.py` (Python 3.13, standard library only) draws the whole 1024x1024 front
page from scratch: masthead, day-in-numbers strip, 13 illustrated story cards
(3 heroes + 10 grid, every card with a scene, a stat ribbon, a status chip, a
source line and a WHY IT MATTERS line), a world map with numbered pins, a
two-column ALSO list, a date-check strip and a chip legend. Fonts are embedded
in the program as compressed data and decoded from memory; the program reads no
other file and writes only `/output/entry.png`.

Run it:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```
