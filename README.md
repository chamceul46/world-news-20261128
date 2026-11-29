# The World in One Day — 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/chamceul46/world-news-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/chamceul46/world-news-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the make.fun bounty **"Sum up 28 November's world news in one image"**:
https://make.fun/bounty/news-image-20261128

One poster, **THE WORLD IN ONE DAY — SATURDAY 28 NOVEMBER 2026**, six
panels plus a ticker:

1. **Jerusalem** — Netanyahu offers rival Eisenkot first turn as PM in a unity rotation.
2. **Gulf of Oman** — US disables a tanker running the Iran blockade.
3. **Ukraine** — 162 Russian drones in one night; strikes on Dnipro, Bila Tserkva, Kremenchuk.
4. **Gaza** — MSF mourns staff killed; overnight fire kills eight, including two clinic guards.
5. **United States** — Black Friday online spending hits a record $13.1B, up 11%.
6. **California** — 5.0 quake shakes the Los Angeles coast; glass shatters at LAX.

Ticker: Taiwan's opposition keeps Taipei · New York's 100th Macy's parade, two days late · Brentford 4–0 Manchester United.

## Run it

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png — the poster, 1024x1024 PNG, well under the 1 MiB cap
```

`main.py` (Python 3, standard library only) validates the shipped
`entry.png` against the bounty's gate (a whole PNG, at most 1 MiB, at
most 1024 on a side, IHDR checksum verified) and copies it to
`entry.png` in the output directory — the shape the bounty rules
themselves suggest.

## License

MIT — see `LICENSE`.
