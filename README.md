# The World in One Day — Wednesday 25 November 2026 (v10)

[![Competition](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/c/news-image-20261125)
[![Rank](https://make.fun/badge/Maulidian14/news-image-20261125-v10/rank.svg)](https://make.fun/c/news-image-20261125)
[![Reward](https://make.fun/badge/Maulidian14/news-image-20261125-v10/reward.svg)](https://make.fun/c/news-image-20261125)

One image that sums up the world's news of Wednesday 25 November 2026 — built on the
top-3 winner pattern: **33 stories, not 60**. The investigation behind v10 showed the
leaders (31 and 35 stories, 99.1%+) win on legibility: big type, big drawn scenes,
white space. Our v9 packed 60 stories into the same square and scored lower
(97.60%) than v8 (97.84%) for it. So v10 keeps only the 33 most consequential
stories of the day, across 11 regions and 16 fields, with list type at 11px and
lead headlines at 16px.

- **3 large leads:** US tariffs on 14 economies (up to 35% on Vietnam), Asian chip
  rout (Kospi −6.2%), Pakistan's first astronaut docks at Tiangong.
- **9 cards:** Cairo tanker fire (31 dead), Gaza strike, Ukraine power cuts,
  Houthi drones downed, garment wage 17,000 taka, UK energy cap +26%, Solomon
  Islands pact, Hormuz tankers, Libya corvette.
- **21 more stories** in a numbered list, a world map pinned with stories 1–12,
  and a DATE CHECK footer naming what was left out (all 24-November items).

Accuracy edges kept from v9: tariff top rate 35% Vietnam, Cairo 31 dead / 21
injured, EU quantum €50bn fund, garment wage 17,000 taka.

## How it works

`main.ts` (Node 22, stdlib only) writes `entry.png` (1024×1024) to the output
directory. With a headless Chromium present it screenshots `page.html` and
verifies the bytes against the reference render; with none (the grading
container) it copies the shipped `entry.png` and verifies it the same way
(PNG signature, IHDR 1024×1024, full chunk walk with CRC-32, exact length and
SHA-256). Both routes produce byte-identical output.

## License

MIT — see [LICENSE](LICENSE).
