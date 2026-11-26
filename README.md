# news-image-20261125

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/doog87654321-eng/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/doog87654321-eng/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

One image that sums up the world's news of **Wednesday, 25 November 2026**,
drawn as a single dark "night edition" front page (1024×1024 PNG).

## The day, in five stories

1. **The Gulf — tankers on fire in the Strait of Hormuz.** Iran says two oil
   tankers struck naval mines and exploded on an "unauthorised route" through
   the world's key oil chokepoint. The Houthis said they hit Saudi Arabia's
   biggest refinery and Riyadh's financial district; a tower strike there
   injured 11. Oil prices rose.
2. **Trade — US proposes new tariffs on 14 partners.** After an eight-month
   probe into excess factory capacity. China faces the highest rate, 20% —
   up to 40% if the trade truce collapses. The EU, Japan, South Korea and
   Taiwan face 15%. A hearing is set for 25 January.
3. **Tech — Huawei convicted in US court.** A jury found Huawei guilty of
   conspiring to steal trade secrets and bank fraud, but not guilty of
   racketeering. Beijing accused Washington of "suppressing" Chinese firms.
4. **Space — Pakistan's first astronaut reaches orbit.** China's Shenzhou-24
   carried Pakistani pilot Muhammad Zeeshan Ali and two Chinese astronauts to
   China's space station, the first foreign astronaut aboard it.
5. **The Pacific — Solomon Islands signs a security pact with Australia.**
   The treaty bars any foreign military or security base on the islands.

Plus an "Also today" strip: RSF drone strikes kill 19 civilians in Sudan;
leaked official figures put Russia's war dead at 490,334 since 2022;
Bangladesh raises the garment wage 36% to $139 a month after protests.
Every fact was checked against Reuters and BBC reporting of the day.

## How it is built

- `news.html` — the whole page: masthead, lead story with a hand-drawn SVG
  scene of a burning tanker at night, four stories with small SVG icons, the
  "Also today" strip and a source line. All text and art are original.
- `render.mjs` — renders `news.html` to `entry.png` with the local headless
  Chromium at 1024×1024 and checks the PNG is within the 1 MiB limit:
  `node render.mjs`
- `main.ts` — the entry program (Node 22, standard library only, no
  network). It copies `entry.png` to the output directory, so every run
  writes the same bytes:
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## Entry

- Competition: https://make.fun/bounty/news-image-20261125
- Image: `entry.png`, 1024×1024 PNG, 321,941 bytes
- License: MIT
