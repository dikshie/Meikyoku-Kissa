# Tokyo & Yokohama Meikyoku Kissa Map Dataset (2026)

Curated directory of **13 currently operating 名曲喫茶 (Meikyoku Kissa / classical music coffeehouses)** across **Tokyo (23-ku & Tama)** and **Yokohama**, verified as of 2026 and formatted with official WGS84 coordinates for clean, zero-error import into **Google My Maps**.

## Dataset Overview

- **CSV Dataset**: [`meikyoku_kissa_tokyo_yokohama.csv`](meikyoku_kissa_tokyo_yokohama.csv) (Google My Maps–ready WGS84 CSV)
- **Markdown Directory**: [`meikyoku_kissa_tokyo_yokohama.md`](meikyoku_kissa_tokyo_yokohama.md) (human-readable regional tables with clickable official links, audio systems, etiquette rules, and Google Maps pins)
- **Anomaly Report**: [`anomaly.csv`](anomaly.csv) (2 parent-lot pins flagged for optional manual visual check)
- **Encoding**: UTF-8 (no BOM), LF line endings, RFC 4180 CSV
- **Coverage**: 13 active venues total — **11 in Tokyo (23-ku)** across 7 wards, **1 in Tokyo (Tama)** (Kokubunji), and **1 in Yokohama** (Kanagawa-ku)
- **Inclusion Scope**: Strict focus on active venues where classical music playback is a documented primary feature; pure jazz kissa (see [`dikshie/kissaten`](https://github.com/dikshie/kissaten)) and permanently closed historic venues are excluded
- **Coordinates**: Verified WGS84 decimal `Latitude` and `Longitude` (6 decimal places, ~0.11 m precision) geocoded via Japan's official Geospatial Information Authority (GSI) Address Search API (`msearch.gsi.go.jp`)

### Regional Breakdown

| City | Count | Areas Covered |
| --- | ---: | --- |
| `Tokyo (23-ku)` | 11 | Bunkyo-ku (Hongo), Chiyoda-ku (Kanda Jinbocho), Meguro-ku (Gakugei-daigaku), Shibuya-ku (Dogenzaka), Shinjuku-ku (Shinjuku), Suginami-ku (Asagaya, Koenji ×2, Ogikubo), Toshima-ku (Kanamecho/Takamatsu, Zoshigaya) |
| `Tokyo (Tama)` | 1 | Kokubunji-shi (Honcho) |
| `Yokohama` | 1 | Kanagawa-ku (Tsuruyacho) |
| **Total** | **13** | |

## CSV Schema

The CSV contains 14 columns (196 total cells including header — well within Google My Maps limits of 2,000 rows, 50 columns, and 40 MB):

| Column | Description |
| --- | --- |
| `Name` | Concise map-pin venue label (`English (日本語)`) |
| `Name_JP` | Exact Japanese venue name |
| `City` | Regional grouping (`Tokyo (23-ku)`, `Tokyo (Tama)`, `Yokohama`) — ideal for pin styling in Google My Maps |
| `Ward_Area` | Ward or city and recognizable neighborhood (e.g., `Shibuya-ku (Dogenzaka)`) |
| `Address` | Clean Japanese street address (including building/floor where applicable) |
| `Latitude` | Verified WGS84 latitude (decimal degrees, 6 decimal places) |
| `Longitude` | Verified WGS84 longitude (decimal degrees, 6 decimal places) |
| `Nearest_Station` | Closest train/subway station and approximate walking time |
| `Audio_System` | Documented speakers, amplifiers, turntables, or gramophones (`Unverified` when undocumented) |
| `House_Rules` | Listening etiquette (silence vs. quiet chat, photo policy, request slips/notebooks, smoking, cash-only) |
| `Hours` | Regular business hours and live/concert notes |
| `Closed_Days` | Regular weekly/seasonal closed days |
| `URL` | Official website, official SNS, or chamber listing URL (`http://` / `https://`) |
| `Notes` | Founding year, architectural/historical highlights, and specialty menu notes |

## Import into Google My Maps

1. Open [Google My Maps](https://www.google.com/maps/d/) and click **Create a new map**.
2. In the default layer, click **Import** and upload `meikyoku_kissa_tokyo_yokohama.csv`.
3. Under **Choose columns to position your placemarks**, check **Latitude** and **Longitude** (confirm `Latitude` maps to Latitude and `Longitude` maps to Longitude), then click **Continue**.
4. Under **Choose a column to title your markers**, select **Name**, then click **Finish**.
5. *(Recommended)* Style pins by region: click **Uniform style** → **Group places by** → **City**.
6. View the map anytime in Google Maps (web or mobile) under **You → Maps**.

## Anomaly Report for Manual Visual Check

[`anomaly.csv`](anomaly.csv) records **2 venues** from the 13-venue dataset where GSI resolved to a parent lot (`番地`) rather than a numbered building (`号`); the remaining **11 venues** matched at exact building-level (`building_go`) precision with zero `High`-severity anomalies:

| Severity | Count | What Is Flagged |
| --- | ---: | --- |
| `High` | 0 | None |
| `Medium` | 2 | Parent-lot (`番地`) GSI resolution where sub-lot `-N` was dropped (`Cafe Ataraxia` in Kanda Jinbocho; `Tsuruyacho Cafe Endomame` in Kanagawa-ku, Yokohama) |
| `Low` | 0 | None |

Because `anomaly.csv` is also Google My Maps–compatible, you can inspect flagged rows via their `Google_Maps_URL` links or import `anomaly.csv` as a dedicated review layer.

## Notable Checked & Excluded Venues (Closed / Unconfirmed as of 2026)

The following notable historic or frequently listed venues were checked and intentionally excluded from the active 2026 CSV:

- **クラシック音楽鑑賞店 バロック (Baroque)** — Musashino-shi (Kichijoji): Permanently closed **December 30, 2025** after 51 years (est. 1974).
- **カフェ・ドゥ・スゥヴェニール (Café de Souvenir)** — Nakano-ku (Nakano): Permanently closed **December 31, 2023**.
- **名曲喫茶 カデンツァ (Cadenza)** — Bunkyo-ku (Hongo): Ended kissaten/cafe service **March 28, 2020** (now operates as an unmanned rental concert salon).
- **名曲喫茶 月草 (Tsukikusa)** — Kunitachi-shi (Naka): Permanently closed physical cafe **December 12, 2020** (online shop only).
- **名曲喫茶 ウィーン (Wien)** — Shinjuku-ku (Yotsuya San'eicho): Permanently closed **April 2009** (earlier Ochanomizu branch also long closed).
- **名曲喫茶 クラシック (Classic)** — Nakano-ku (Nakano): Permanently closed **2005** (fixtures, records, and spirit inherited by *Meikyoku Kissa Renaissance* in Koenji).
- **名曲喫茶 カオリ座 (Kaoriza)** — Shinjuku-ku (Hyakunincho / Okubo): Excluded because active 2026 operating status could not be confirmed amid conflicting closure/suspension reports.

*(Note: **珈琲の詩** in Takatsu-ku, Kawasaki is an active 1976 meikyoku kissa, excluded solely because Kawasaki lies outside the Tokyo/Yokohama scope.)*

## Local Utility Scripts

The Python 3 (stdlib-only) scripts used to geocode, validate, and render this dataset live under `scripts/` (ignored by git via `.gitignore`):

### 1. GSI Geocoder & Anomaly Detector (`scripts/geocode_gsi.py`)

```bash
# Live re-geocode and regenerate anomaly.csv (saving raw GSI cache)
.venv/bin/python scripts/geocode_gsi.py --save-cache-json data/gsi_cache.json

# Dry-run without modifying files
.venv/bin/python scripts/geocode_gsi.py --dry-run

# Offline replay from saved GSI cache
.venv/bin/python scripts/geocode_gsi.py --from-cache-json data/gsi_cache.json
```

### 2. Google My Maps CSV Validator (`scripts/validate_gmaps_csv.py`)

```bash
.venv/bin/python scripts/validate_gmaps_csv.py meikyoku_kissa_tokyo_yokohama.csv --closed-json data/closed_venues.json
.venv/bin/python scripts/validate_gmaps_csv.py anomaly.csv
```

### 3. Markdown Directory Generator (`scripts/generate_markdown.py`)

```bash
# Regenerate meikyoku_kissa_tokyo_yokohama.md
.venv/bin/python scripts/generate_markdown.py

# Verify byte-for-byte parity with the CSV
.venv/bin/python scripts/generate_markdown.py --check
```
