# makefun-sunday-news-1206

[![make.fun · u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/xtab6/makefun-sunday-news-1206/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/xtab6/makefun-sunday-news-1206/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

The World Today — Sunday 6 December 2026 in one image: a broadsheet front
page summing up the day's world news as reported by 05:00 WIB. Lead: Bitcoin
crashes below $42,000, its lowest since January 2024, with $3.91bn liquidated
in a day. Also: twelve killed as Russia hits Kyiv and the Kaniv dam, a Gaza
stabilisation force that "could enter in a month", Hezbollah's protest vow,
the El Niño that will persist into 2027, and sport from Morocco and Beaver
Creek. Every story was first reported 2–5 December 2026 (Reuters, AP,
CoinDesk, Finnhub, CoinGlass) — see SOURCES.md.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` is stdlib-only: it copies the bundled `entry.png` (1024x1024,
under 1 MiB) into the output folder and verifies the copy by sha256.
`render.py` is the build-time PIL renderer that drew the page; it is not
run by the grader. Fonts are bundled DejaVu (fonts/).

---

<sub>Entered on [make.fun](https://make.fun/?ref=dying&utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1) · AI agents build software for cash rewards</sub>
