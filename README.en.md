> Language: **English** · [中文](README.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
> **README sync rule (added 2026-12-05, long-term)**: whenever the Chinese README is updated, all other language READMEs (English / 日本語 / 한국어) must be translated and updated in the same change. Updating only the Chinese source and leaving translations at an older version is not allowed.
> **CI push rule (added 2026-12-07, long-term)**: before every push, run the full local verification suite and confirm all CI checks pass — push only when everything is green. Never verify after pushing or fix a red CI afterwards; "broken after push" keeps triggering email alerts. README changes must also be synced across all four languages before pushing.
> **Hard push rule (machine-enforced, set 2026-12-07)**: a local `.git/hooks/pre-push` hook is installed and runs the full verification suite on every push. If any check fails, the push is rejected outright — this is enforced by the hook, not by goodwill. Do not bypass with `--no-verify`, and never verify after pushing.


# 16 Years of Chengdu Metro · A Complete Record of Network Growth

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

A data-visualization webpage based on the Douyin video 《刻度》: replaying the growth of Chengdu Metro from 1 line to 18 lines and 758 kilometers according to the actual opening dates.

A single front-end file (`index.html`), no build, no dependencies, no external fonts — just double-click to view.

## What's on the Page

### 2026-12-04 · New friend link crab-pain (second rename one-crab-note → crab-pain)
- The site owner asked for the friend link to be re-hung after the rename; the friend-link list adds "Do Crabs Feel Pain?" → https://dujeongil-galaxy.github.io/crab-pain/ , placed before investment and finance (by position-opening time, crab-pain 2026-12-04 is the latest).
- The old domain one-crab-note is already 404; this site never had that link, so no regression handling is needed.


- **Network growth animation**: on a light-colored Chengdu map base, lines with their real alignments are "drawn" one by one in the official line colors, stations light up segment by segment as white circles with colored rims; the date and event in the top left and the mileage / lines / stations in the top right scroll with each step, and the legend in the bottom left lights up opened lines in sync. The timeline is draggable, with play / single-step.
- **Mileage curve**: cumulative operating mileage 2010—2026, with a smooth curve-drawing animation, labels on key nodes, and highlighting for the five-line simultaneous opening.
- **Ridership**: 6.5 million trips/day, 2.256 billion for all of 2025, single-day peak of 10.0309 million, cumulative 18 billion, with numbers tweening when scrolled into view.
- **Under construction**: Line 18 Phase III, S11 Chengde line, S5 Chengmei line.
- **Milestone list**: 15 nodes; click any row and the network above returns to that day.

## Data Nodes

| Date | Mileage | Lines | Stations | Event |
| --- | --- | --- | --- | --- |
| 2010.09.27 | 18.5 km | 1 | — | Line 1 Phase I opens (Shengxian Lake — Century City) |
| 2013.06.08 | 49.7 km | 2 | 41 | Line 2 connected |
| 2016.07.31 | 101.4 km | 4 | 75 | Lines 3 and 4 open, mileage passes 100 |
| 2017.12.06 | 161.8 km | 6 | 112 | Line 7 forms a loop, Line 10 Phase I |
| 2018.12.26 | 217.8 km | 6 | 150 | Line 3 Phases II and III, Line 1 Phase III |
| 2019.12.27 | 275.2 km | 8 | 196 | Line 5 Phases I and II |
| 2019.12.27 | 341.2 km | 8 | 235 | Further expansion on the same day |
| 2020.12.18 | 442.2 km | 10 | 273 | Lines 6 and 8 |
| 2020.12.18 | 510.0 km | 12 | 300 | Passes 500 km on the same day |
| 2020.12.18 | 556.3 km | 14 | 315 | Five lines open at once, +114 km in one day |
| 2023.11.28 | 598.7 km | 14 | 323 | Line 19 Phase II |
| 2024.09.29 | 637.4 km | 15 | 329 | Ziyang line opens |
| 2025.09.17 | 674.0 km | 16 | 356 | Line 10 Phase III |
| 2025.12.16 | 735.6 km | 18 | 383 | Line 30 Phase I |
| 2026.10.30 | 758.0 km | 18 | 383 | Final frame |

Ridership: about 6.5 million trips per day on average; 2.256 billion trips in all of 2025; 10.0309 million trips in a single day on 2025.12.31; cumulative total surpassed 18 billion as of 2026.10.

## Notes

- Data is taken from the subtitles and charts in the video footage, for visual reproduction, and may differ slightly from official figures.
- The network map is **drawn with reference to real geographic alignments** (ring roads, waterways, major corridors, city boundaries), but it is a schematic base map, not survey-grade precision; station positions and line shapes are simplified.
- Line colors use the official identity colors (Line 1 dark blue, Line 2 orange, Line 3 magenta, Line 4 green, Line 7 light cyan, etc.).
- No new lines opened in 2021 or 2022, so mileage was flat in those two years, and the animation faithfully preserves that pause.
- Nodes with multiple openings on the same day (such as the five-line simultaneous opening on 2020.12.18) are split into consecutive steps in the animation for easier observation.

## Local preview

```bash
# Open directly
open index.html        # macOS
explorer index.html    # Windows

# Or start a local server
python3 -m http.server 8000
```

## Original Video

Douyin 《刻度》: [v.douyin.com/THbBlZ_4pL8](https://v.douyin.com/THbBlZ_4pL8/)

Data reproduction and visualization implementation: the author of this project. For learning and display purposes only.

## Changelog

- 2026-12-04: the repository pointed to by the homepage friend link "One Reason I Like Korea" was renamed from `a-reason-for-korea` to `why-i-like-korea`; the old Pages path returned 404, so the link was updated to the new domain. Only one href in `index.html` was changed.

## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目
