# 29 November 2026: World News in One Image

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Totoiswanto23/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Totoiswanto23/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

Sum up 29 November's world news in one image — an entry for make.fun's
[news-image-20261129](https://make.fun/bounty/news-image-20261129) bounty ($100).

## The image

A newspaper front page, "WORLD NEWS — SUNDAY, 29 NOVEMBER 2026", with six
stories verified from live news sources on 29 November 2026:

1. **Spain votes today** — snap general election; 38.7 million vote,
   polls open 9am; right leads, Vox may hold the balance.
   (Euronews / Reuters live)
2. **Taiwan: KMT wins 11–10** — local elections; nuclear referendum
   passes, 7.4m yes to 4.6m no; DPP gains ground.
   (Central Election Commission via CNA / asdtw.org)
3. **Israel unity talks today** — Netanyahu offers rival Eisenkot first
   turn as PM; talks open 10am in Jerusalem. (Reuters / CNN)
4. **OPEC+ meets today** — ministers set 2027 oil quotas as Hormuz
   flows run at half their pre-war level. (WSJ / Reuters)
5. **Russell on pole in Qatar** — penultimate F1 race today at Lusail,
   7pm; champion Antonelli starts second. (Formula 1 / Wikipedia)
6. **Davis Cup final today** — Italy v Spain in Bologna, 3pm; Alcaraz
   leads Spain after a 2–0 win over Britain. (Reuters)

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```

`main.ts` (Node 22, standard library only) copies `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png`, checks it is a whole PNG of at most
1 MiB and 1024×1024, and verifies the copy byte for byte. No network.
Two runs write the same bytes.

## License

MIT — see [LICENSE](LICENSE).
