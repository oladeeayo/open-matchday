# open-matchday

**Free, daily-updated open football data for 2026/27 — 147 competitions, 18,700+ results, 12,300+ fixtures, match stats, xG, goal events, player box scores & pre-match odds as clean CSVs.**

[![Updated daily](https://img.shields.io/badge/data-updated%20daily-16a34a)](build_summary.json)
[![Competitions](https://img.shields.io/badge/competitions-147-2563eb)](LEAGUE_INDEX.md)
[![Matches](https://img.shields.io/badge/results-18%2C700%2B-0f172a)](build_summary.json)
[![Season 2026/27](https://img.shields.io/badge/season-2026%2F27-0284c7)](LEAGUE_INDEX.md)
[![Format CSV](https://img.shields.io/badge/format-UTF--8%20CSV-475569)](DATA_DICTIONARY.md)
[![No API key](https://img.shields.io/badge/API%20key-none-16a34a)](#quick-start)

Clean, keyless, open football (soccer) datasets covering the **Premier League, La Liga, Serie A, Bundesliga, Ligue 1**, **UEFA Champions / Europa / Conference Leagues**, domestic cups, top European divisions, EFL 1–4, Scotland 1–4, Brasileirão, Liga Profesional, MLS, Liga MX, Saudi Pro League, J1 League, and **130+ more leagues worldwide** — refreshed automatically every day at **00:00 UTC**.

No API key. No signup. No rate limits. Just plain UTF-8 CSV you can `curl`, stream via jsDelivr CDN, or query straight over HTTP with **pandas**, **Polars**, **DuckDB**, **R**, or **JavaScript**.

```bash
curl -O https://raw.githubusercontent.com/oladeeayo/open-matchday/master/data/ENG_1_premier-league/results_2627.csv
```

> **Season code:** `2627` = 2026/27. Calendar-year leagues (Brazil, Argentina, Mexico, USA, Sweden, Norway, Peru, Japan, China) run Jan–Dec and include their early-2026 matches.

---

## Why open-matchday?

| | |
|---|---|
| **Competitions** | **147** across Europe, South America, North America, Asia, Africa & Oceania ([LEAGUE_INDEX.md](LEAGUE_INDEX.md)) |
| **Finished matches** | **18,700+** results and growing daily ([build_summary.json](build_summary.json)) |
| **Upcoming fixtures** | **12,300+** fixtures |
| **Core match stats** | Scores, HT scores, shots, SOT, fouls, yellow/red cards, corners (**full-match + 1H/2H splits**) |
| **Enriched stats** *(rolling out)* | `xG`, `xGOT`, `xA`, big chances, box shots, box touches, possession, passes, crosses, saves, offsides, blocked shots |
| **Goal events & players** *(rolling out)* | Minute, side (`H`/`A`), running score, scorer, assist, type (`goals_2627.csv`) + player box scores & minutes (`players_2627.csv`, **62 competitions**) |
| **Pre-match odds** | Multi-bookmaker 1X2, over/under, BTTS, handicaps & HT/FT scopes (`odds_*.csv`) |
| **Update cadence** | Daily at **00:00 UTC** via GitHub Actions (validated before publish) |
| **Access** | Raw GitHub, jsDelivr CDN, ZIP download, shallow `git clone` |
| **Cost** | Free for informational, research, and non-commercial use |

---

## Quick Start

### Python (`pandas`)
```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/oladeeayo/open-matchday/master/data"
df = pd.read_csv(f"{BASE}/ENG_1_premier-league/results_2627.csv")

df[df.gw == 6]                                                       # one matchday
df[df.home == "Arsenal"]                                             # one team at home
df.groupby("home")["ft_home"].mean().sort_values(ascending=False)    # avg home goals
```

### DuckDB (query directly over HTTP, zero download)
```sql
SELECT home,
       count(*)          AS played,
       avg(ft_home)      AS avg_goals,
       avg(home_corners) AS avg_corners
FROM read_csv_auto(
  'https://raw.githubusercontent.com/oladeeayo/open-matchday/master/data/ENG_1_premier-league/results_2627.csv'
)
GROUP BY home
ORDER BY avg_goals DESC;
```

### Python (`polars`)
```python
import polars as pl
df = pl.read_csv("https://cdn.jsdelivr.net/gh/oladeeayo/open-matchday@master/data/ESP_1_la-liga/results_2627.csv")
print(df.head(5))
```

### R
```r
df <- read.csv("https://raw.githubusercontent.com/oladeeayo/open-matchday/master/data/ITA_1_serie-a/results_2627.csv")
subset(df, home == "Inter")
```

### JavaScript / Browser (`fetch`)
```js
const url = "https://cdn.jsdelivr.net/gh/oladeeayo/open-matchday@master/data/ENG_1_premier-league/fixtures_2627.csv";
const csv = await fetch(url).then((r) => r.text());
```

### Download options
- **ZIP (all 147 competitions):** `https://github.com/oladeeayo/open-matchday/archive/refs/heads/master.zip`
- **Shallow clone:** `git clone --depth 1 https://github.com/oladeeayo/open-matchday.git`
- **Edge CDN (faster for web apps):** `https://cdn.jsdelivr.net/gh/oladeeayo/open-matchday@master/data/<FOLDER>/results_2627.csv`
- **Reproducible pin:** replace `@master` with a specific commit SHA from `git rev-parse HEAD`.

---

## Per-Competition Files

```text
data/ENG_1_premier-league/
  results_2627.csv        finished matches: scores, HT, shots, corners (1H/2H), cards,
                          possession, passes, crosses, xG/xGOT/xA, big chances, box shots
  fixtures_2627.csv       upcoming fixtures (gw, date, time, home, away)
  goals_2627.csv          goal-by-goal events (minute, score, scorer, side, assist, type)
  players_2627.csv        player box scores & minutes (where ESPN rosters are available)
  odds_fixtures_2627.csv  upcoming fixtures joined to pre-match best odds
  odds_1x2_2627.csv       full-time 1X2 opening & current bookmaker prices
  odds_markets_2627.csv   1X2, DC, O/U, BTTS, DNB, handicaps, HT/FT across FT/1H/2H
  over25_2627.csv         next-round Poisson O2.5 baseline check (informational only)
```

> **Note:** Newly added enrichment fields (`xG`, `xGOT`, `xA`, `big_chances`, `box_shots`, `box_touches`, `possession`, `passes`, `crosses`, `saves`, `offsides`, `players_2627.csv`, and expanded `goals_2627.csv`) are populated as the daily build refreshes each competition.

---

## Popular Competitions

Folder names follow `<COUNTRY>_<TIER>_<league-slug>`:

| Folder | Competition | Folder | Competition |
|---|---|---|---|
| `ENG_1_premier-league` | Premier League | `NED_1_eredivisie` | Eredivisie |
| `ESP_1_la-liga` | La Liga | `POR_1_primeira-liga` | Primeira Liga |
| `GER_1_bundesliga` | Bundesliga | `BEL_1_pro-league` | Belgian Pro League |
| `ITA_1_serie-a` | Serie A | `TUR_1_super-lig` | Süper Lig |
| `FRA_1_ligue-1` | Ligue 1 | `SCO_1_premiership` | Scottish Premiership |
| `UEFA_1_champions-league` | UEFA Champions League | `ENG_2_championship` | EFL Championship |
| `UEFA_1_europa-league` | UEFA Europa League | `BRA_1_serie-a` | Brasileirão Série A |
| `UEFA_1_conference-league` | UEFA Conference League | `ARG_1_liga-profesional` | Liga Profesional |
| `USA_1_mls` | Major League Soccer | `MEX_1_liga-mx` | Liga MX |
| `SAU_1_pro-league` | Saudi Pro League | `JPN_1_j1-league` | J1 League |

Full list of all **147 competitions**: **[LEAGUE_INDEX.md](LEAGUE_INDEX.md)**.  
Field-by-field schema & nullability: **[DATA_DICTIONARY.md](DATA_DICTIONARY.md)**.

---

## How It Is Built

A dependency-free Python pipeline merges multiple keyless public sources daily, normalises team names & dates, deduplicates cross-source overlaps, validates invariants, and publishes only green builds:

```text
OpenLigaDB ──────────┐
fixturedownload.com ─┤
ESPN site API ───────┼─► merge / normalise / dedupe ─► enrich (FotMob + Flashscore) ─► data/<league>/*.csv
football-data.co.uk ─┤
Soccerway ───────────┘
```

- **Match & stats merge priority:** `OpenLigaDB > fixturedownload > ESPN > football-data.co.uk > Soccerway`.
- **Enrichment:** ESPN summaries (**62 competitions** — goal events, possession, passes, crosses, player box scores & minutes), FotMob (1H/2H corners + xG/big chances where available), and Flashscore (xG, xGOT, xA, big chances, box shots, box touches, 1H/2H corners, pre-match odds).

---

## Limitations

- **Not live / in-play:** refreshed once daily at 00:00 UTC.
- **Nulls are real:** blank means no free source provided that field — never `0`.
- **Uneven depth across tiers:** top European and global divisions carry rich stats, xG, goals, and player box scores; semi-pro / regional / U21 divisions carry scores and basic fixtures only.
- **Provider spelling:** team names follow the winning source; the same club may differ across competitions.
- **Kickoff times:** fixed CET-1 (UTC+1) convention, so summer fixtures can be 1 hour off local time.

---

## Projects Using This Data

Building an app, dashboard, notebook, model, or research paper with `open-matchday`? **We'd love to feature it here!**

- **[Slip.Tools](https://slip.tools)** — free football predictions, league trends, slip studio & booking code converter powered by `open-matchday`.

### Add your project
To get listed here, **[open a GitHub issue](https://github.com/oladeeayo/open-matchday/issues/new?title=Add+project%3A+%3CYour+Project+Name%3E&body=Project+name%3A%0ALink%3A%0AWhat+it+does+(1%E2%80%932+lines)%3A%0AWhich+files%2Fleagues+you+use%3A)** (or submit a PR adding one bullet above) with:
- Your project **name** and **link**
- A **1–2 line description** of what it does
- Which **files or competitions** you use

Projects of any size are welcome — personal tools, notebooks, blogs, visualizations, papers, and open-source apps.

---

## License, Attribution & Citation

Shared for **informational, research, educational, and non-commercial use**.

- **You may** use it in personal projects, research, journalism, dashboards, and open-source tools with attribution linking to this repository.
- **You may not** resell it, charge for access, or redistribute it as a commercial data feed.
- Upstream provider terms remain with their respective providers — see **[DISCLAIMER.md](DISCLAIMER.md)**.

Machine-readable citation metadata is in [CITATION.cff](CITATION.cff):

```bibtex
@misc{openmatchday2026,
  title        = {open-matchday: free 2026/27 football results, fixtures, stats, xG, player box scores and odds},
  author       = {{open-matchday contributors}},
  year         = {2026},
  howpublished = {\url{https://github.com/oladeeayo/open-matchday}},
  note         = {Season 2026/27, 147 competitions, daily UTC refresh}
}
```

*Not affiliated with any league, club, federation, or commercial data provider. Feedback, data requests, and PRs are welcome in Issues.*
