
# NFL Analytics Open Data (Pigskin Nightly)

Weekly NFL team, referee, clock, weather and scheme metrics from play-by-play. Updated every week from the live data on [pigskinnightly.com](https://pigskinnightly.com/lab?utm_source=github).

Last update: **2026-12-28** · 77 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/nfl-analytics-open-data/main/data/"
df = pd.read_csv(base + "standings-rows.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/nfl-analytics-open-data", "standings-rows")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/nfl-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/nfl-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/nfl-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24786119
- Live JSON API: https://pigskinnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### standings
Deserved standings: real record vs the record the play-by-play says each team earned.

- `data/standings-rows.csv` (32 rows, 29 columns)
- `data/standings-conferences.csv` (2 rows, 2 columns)
- `data/standings-borrowed.csv` (3 rows, 29 columns)
- `data/standings-lockedOut.csv` (3 rows, 29 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=standings

### clock
Clock IQ: end-of-half and end-of-game clock management by team, plus the key moments.

- `data/clock-teams.csv` (32 rows, 30 columns)
- `data/clock-moments.csv` (176 rows, 12 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=clock

### refs
Referee crews this season: flags, yards and win-probability swing per game, home share.

- `data/refs-crews.csv` (19 rows, 30 columns)
- `data/refs-types.csv` (50 rows, 2 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=refs

### refhistory
Referee careers since 1999 and league-wide flag eras.

- `data/refhistory-refs.csv` (41 rows, 21 columns)
- `data/refhistory-eras.csv` (28 rows, 4 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=refhistory

### sliding
Sliding doors: the plays that flipped each game and the alternative outcomes.

- `data/sliding-games.csv` (238 rows, 27 columns)
- `data/sliding-top.csv` (235 rows, 20 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=sliding

### market
Market vs snaps: the betting line, the real result and what the snaps deserved, per game and team.

- `data/market-games.csv` (238 rows, 30 columns)
- `data/market-teams.csv` (32 rows, 19 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=market

### scheme
Scheme DNA: offensive and defensive tendencies per team.

- `data/scheme-teams.csv` (32 rows, 47 columns)
- `data/scheme-traits.csv` (18 rows, 4 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=scheme

### paid
Paid vs played: salary cap on the field, idle and injured money, bargains, quarterbacks.

- `data/paid-teams.csv` (32 rows, 99 columns)
- `data/paid-bargains.csv` (18 rows, 30 columns)
- `data/paid-waiting.csv` (18 rows, 30 columns)
- `data/paid-injured.csv` (18 rows, 30 columns)
- `data/paid-quarterbacks.csv` (46 rows, 30 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=paid

### loud
Home field: crowd noise proxy, false starts and home edge per stadium and season.

- `data/loud-venues.csv` (32 rows, 28 columns)
- `data/loud-ghosts.csv` (15 rows, 28 columns)
- `data/loud-seasons.csv` (28 rows, 12 columns)
- `data/loud-buckets.csv` (5 rows, 4 columns)
- `data/loud-roofs.csv` (2 rows, 4 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=loud

### turf
Grass vs artificial turf: injury rate ratios by region, surface, season and position.

- `data/turf-regions.csv` (16 rows, 10 columns)
- `data/turf-surfaces.csv` (7 rows, 6 columns)
- `data/turf-seasons.csv` (18 rows, 9 columns)
- `data/turf-positions.csv` (8 rows, 9 columns)
- `data/turf-stadiums.csv` (32 rows, 21 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=turf

### weather
Weather effects: scoring, unders, pass rate and EPA by temperature, wind and sky.

- `data/weather-temp.csv` (7 rows, 10 columns)
- `data/weather-wind.csv` (5 rows, 10 columns)
- `data/weather-sky.csv` (5 rows, 10 columns)
- `data/weather-combo.csv` (4 rows, 5 columns)
- `data/weather-domeCold-teams.csv` (11 rows, 9 columns)
- `data/weather-hostsCold.csv` (15 rows, 10 columns)
- `data/weather-qbs-best.csv` (6 rows, 15 columns)
- `data/weather-qbs-worst.csv` (6 rows, 15 columns)
- `data/weather-coldest.csv` (8 rows, 25 columns)
- `data/weather-windiest.csv` (6 rows, 25 columns)
- `data/weather-snowiest.csv` (6 rows, 25 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=weather

### forecast
Forecast for this week's outdoor games: temperature, wind, precipitation.

- `data/forecast.csv` (11 rows, 24 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=forecast

### validation
Model validation: calibration of win probability, luck regression, market gaps.

- `data/validation-calib.csv` (10 rows, 4 columns)
- `data/validation-luck.csv` (5 rows, 6 columns)
- `data/validation-market-quartiles.csv` (4 rows, 4 columns)
- `data/validation-clock-pts.csv` (32 rows, 4 columns)
- `data/validation-clock-trend.csv` (13 rows, 3 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=validation

### coaches
Coaches Lab: all 32 head coaches graded 0-100 (fourth downs, clock, challenges, one-score games), play-calling style, tenure, hot seat, and every career season since 1999.

- `data/coaches-coaches.csv` (32 rows, 74 columns)
- `data/coaches-careerSeasons.csv` (214 rows, 14 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=coaches

### drives
Drive Charts: every drive of the regular season (team, start, end, result, plays, yards, EPA), team drive profiles (EPA per drive, scoring and touchdown rate, start, three-and-outs) and the best drives.

- `data/drives-teams.csv` (32 rows, 13 columns)
- `data/drives-best.csv` (25 rows, 19 columns)
- `data/drives-drives.csv` (5225 rows, 19 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=drives

### identity
Offensive Identity: all 32 offenses on ten axes (early-down pass rate, pace, depth of target, play action, shotgun, rush and pass EPA, explosive plays, red-zone TDs, fourth-down aggressiveness) with league ranks, a rule-based label and defense ranks.

- `data/identity-axes.csv` (10 rows, 6 columns)
- `data/identity-defenseAxes.csv` (4 rows, 6 columns)
- `data/identity-labelRules.csv` (10 rows, 2 columns)
- `data/identity-teams.csv` (32 rows, 37 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=identity

### player-game-epa
One row per player per NFL game in the 2025 and 2026 seasons (regular season and playoffs): game, player and team identifiers, kickoff and end time, and Pigskin Nightly's own per-game efficiency figures built from every snap, namely expected points added in total and per play, and the share of plays with positive EPA, overall and split by role (as passer on dropbacks including sacks and scrambles, as rusher on designed runs, as receiver on targets), with the play counts we use as denominators. Every number is computed by Pigskin Nightly and released under CC BY 4.0; official box-score statistics (yards, touchdowns, attempts, receptions) are deliberately not included.

- `data/player-game-epa.csv` (10273 rows, 28 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=player-game-epa

### context
Weather and travel context for every NFL game since 1999: stadium (coordinates, altitude, roof, surface), kickoff weather (temperature, wind, precipitation, humidity), and per team the distance travelled, time zones crossed, body-clock kickoff time, rest days and international games.

- `data/context-cold-cells.csv` (3 rows, 35 columns)
- `data/context-rest-cells.csv` (5 rows, 11 columns)
- `data/context-clock-cells.csv` (4 rows, 11 columns)
- `data/context-season-teams.csv` (32 rows, 13 columns)
- `data/context-travel-km.csv` (4 rows, 11 columns)
- `data/context-travel-tz.csv` (7 rows, 11 columns)
- `data/context-passing-temp.csv` (7 rows, 14 columns)
- `data/context-passing-wind.csv` (5 rows, 14 columns)
- `data/context-records-snow.csv` (8 rows, 17 columns)
- `data/context-records-coldest.csv` (8 rows, 17 columns)
- `data/context-records-hottest.csv` (5 rows, 17 columns)
- `data/context-records-windiest.csv` (8 rows, 17 columns)
- `data/context-records-longestTrips.csv` (8 rows, 20 columns)
- `data/context-altitude-cells.csv` (2 rows, 11 columns)
- `data/context-fieldGoals-dist.csv` (4 rows, 2 columns)
- `data/context-fieldGoals-temp.csv` (4 rows, 13 columns)
- `data/context-fieldGoals-wind.csv` (4 rows, 13 columns)
- `data/context-fieldGoals-curve.csv` (41 rows, 7 columns)
- `data/context-venues.csv` (67 rows, 25 columns)

Live JSON: https://pigskinnightly.com/api/lab?part=context

## Point-in-time and versions

- Data as of: **2026-12-28T06:00:03Z** (time of this export, UTC). Each table reflects Pigskin Nightly's live data at that moment; the most recent data refresh behind these tables was 2026-12-28T04:31:06.589Z (per table: `datapackage.json`, field `data_as_of`).
- Model version: `lab-methods:v1.0-v1.1 (last change 2026-12-21); in-season models refit on each play-by-play update; code 7b2357f5` (model identifiers published by the site's open API and the short hash of the site code in production when the export ran). The same value is in `datapackage.json` (`model_version`).
- This GitHub / Hugging Face / Kaggle copy is **overwritten every week** and current-season tables are recomputed, so figures can change between weeks (late corrections, model retraining). For point-in-time research (backtests, reproducible papers) use the **monthly Zenodo versions**: each one is frozen, never edited, and has its own DOI (all versions: https://doi.org/10.5281/zenodo.24786119).
- Game, match and fight times: `start_utc` and `end_utc` are ISO 8601 UTC. `end_utc` is filled only from a recorded time (never estimated) and is empty when unknown or when the game has not finished.
  - start_utc: Scheduled kickoff time in UTC: from the official schedule (Eastern Time kickoffs converted to UTC) for every game since 1999, and from the live scoreboard for the current season.
  - end_utc: Wall-clock time in UTC, to the second, of the final END GAME entry of the official play-by-play, recorded for every completed game since the 2025 season (games from 2026-12-21 on captured live as they end); null for earlier games and for games not yet finished.
  - `clock-moments`: end_utc filled in 175 of 176 rows (earliest 2026-09-10)
  - `sliding-games`: end_utc filled in 235 of 238 rows (earliest 2026-09-10)
  - `sliding-top`: end_utc filled in 232 of 235 rows (earliest 2026-09-10)
  - `market-games`: end_utc filled in 235 of 238 rows (earliest 2026-09-10)
  - `weather-coldest`: end_utc filled in 0 of 8 rows
  - `weather-windiest`: end_utc filled in 0 of 6 rows
  - `weather-snowiest`: end_utc filled in 0 of 6 rows
  - `forecast`: end_utc filled in 0 of 11 rows
  - `drives-best`: end_utc filled in 24 of 25 rows (earliest 2026-10-02)
  - `drives-drives`: end_utc filled in 5144 of 5225 rows (earliest 2026-09-10)
  - `player-game-epa`: end_utc filled in 10216 of 10273 rows (earliest 2025-09-05)
  - `context-records-snow`: end_utc filled in 0 of 8 rows
  - `context-records-coldest`: end_utc filled in 0 of 8 rows
  - `context-records-hottest`: end_utc filled in 0 of 5 rows
  - `context-records-windiest`: end_utc filled in 0 of 8 rows
  - `context-records-longestTrips`: end_utc filled in 0 of 8 rows

## How to cite
DOI: [10.5281/zenodo.24786119](https://doi.org/10.5281/zenodo.24786119) (Zenodo, always resolves to the latest version)


> Source: Pigskin Nightly, pigskinnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Pigskin Nightly with a link to https://pigskinnightly.com.
Full terms: https://pigskinnightly.com/data-license

```bibtex
@dataset{nfl_analytics_open_data,
  title     = {NFL Analytics Open Data (Pigskin Nightly)},
  author    = {Pigskin Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://pigskinnightly.com/lab},
  doi       = {10.5281/zenodo.24786119}
}
```

## Notes

- Metrics are computed by Pigskin Nightly from public game data; definitions and methods are on https://pigskinnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
