# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/epul2/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/epul2/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A working entry for the make.fun bounty "Sum up 26 November's world news in one image": a program that writes one image of the day's world news to `/output/entry.png`. An AI judge compares the images two at a time, and the 50 best share $100.

## The image

A one-page newspaper, "THE WORLD IN ONE DAY", dated **Thursday, 26 November 2026**:

- **Lead:** the US announces new tariffs on 14 countries over industrial overcapacity; Japan, the EU, Singapore, Thailand, Malaysia and Vietnam are among the targets, and South Korea says the proposed rates reach 25%.
- **Energy:** the Houthis claim an attack on Saudi Arabia's largest refinery; Iran claims at least 2 ships hit mines in the Strait of Hormuz; Brent crude rises to $94.71.
- **Disaster:** a fuel tanker overturns and burns on Cairo's Ring Road, killing 30; rescuers search for 13 workers trapped in a flooded illegal gold mine in West Java, with 13 already confirmed dead.
- **Law:** an Israeli judge recommends prosecutors rethink or drop the most serious bribery charge in Netanyahu's corruption case.
- **Markets:** Asia rebounds — the Nikkei rises 1.6% and the Kospi 1.9% — while Nvidia closes 3.9% lower at $149.30.
- **War:** a drone attack in Kuwait kills 2 Italian technicians.
- **In brief:** Kim Jong Un warns that challenging North Korea's nuclear status means war; the Bank of Korea raises rates 25 bps to 3.25%; the Bank of Japan's Tamura signals a faster rate rise; a Houthi strike halts the Jazan refinery, killing 1 Nepalese worker.

The hero illustration (a container ship at a foggy port at dawn, stamped customs documents and a cracked dollar coin) is an original illustration made for this entry; it is not a photograph of a real event.

## How it works

`main.ts` (Node 22, standard library only) copies `entry.png` from the repository root to `/output/entry.png`. That is all the program has to do. The image was laid out in `page.html` and rendered to `entry.png` (1024×1024, under 1 MiB) with a headless browser.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
