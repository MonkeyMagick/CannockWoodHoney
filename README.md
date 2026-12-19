# Cannock Wood Honey

Static site for Cannock Wood Honey, ready for GitHub Pages. There is no build step and no server backend.

- `index.html` — brand landing page, live Cannock Wood weather, seasonal forage, and a short bee-house summary
- `dashboard.html` — hive telemetry dashboard
- `data.json` — weather-station and hive readings, updated by the bee-house Android device

Both pages load `./data.json` in the browser. Serve the folder over HTTP (GitHub Pages, or locally with `python3 -m http.server`) so that fetch can read the file.

## Updating `data.json` from Android

The phone or tablet in the bee house can rewrite `data.json` and push it to GitHub (Termux, Tasker, or a small script). Keep the same keys. After a successful push, GitHub Pages will show the new readings on the next refresh.

Set `meta.data_mode` to `"live"` and `meta.sample_label` to `"Live bee-house readings"` once the figures are real. Until then the pages show a **Sample / Synthetic Data** badge.

`meta.last_updated` should be an ISO-8601 timestamp in UTC, for example `2026-12-19T06:00:00+00:00`.

### Top-level shape

```json
{
  "meta": { },
  "weather_station": { },
  "hives": [ ]
}
```

### `meta`

| Field | Meaning |
| --- | --- |
| `site_name` | `Cannock Wood Honey` |
| `station_name` | `Cannock Wood Bee House` |
| `location` | `Cannock Wood, Staffordshire` |
| `latitude`, `longitude` | Station coordinates |
| `timezone` | `Europe/London` |
| `last_updated` | Time of the latest reading |
| `data_mode` | `"synthetic"` or `"live"` |
| `sample_label` | Badge text shown on both pages |

### `weather_station`

`latest` is the newest outdoor reading. `readings_15min` holds the last 24 hours at 15-minute intervals (96 points). `daily_values` holds one summary per day for the last 14–30 days.

**15-minute weather reading**

```json
{
  "timestamp": "2026-12-19T06:00:00+00:00",
  "outdoor_temp_c": 4.5,
  "humidity_pct": 94,
  "pressure_hpa": 1014.8,
  "wind_speed_mph": 8.7,
  "rainfall_mm": 0.0,
  "bee_house_temp_c": 6.2
}
```

`latest` may also include `rainfall_today_mm`.

**Daily weather summary**

```json
{
  "date": "2026-12-19",
  "outdoor_temp_c_min": 2.1,
  "outdoor_temp_c_max": 7.4,
  "outdoor_temp_c_avg": 4.8,
  "humidity_pct_avg": 91,
  "pressure_hpa_avg": 1013.2,
  "wind_speed_mph_avg": 7.1,
  "wind_speed_mph_max": 14.6,
  "rainfall_mm_total": 2.0,
  "bee_house_temp_c_avg": 6.7
}
```

### `hives`

Each hive has `id`, `name`, `location_note`, `latest`, `readings_15min`, and `daily_values`.

The dashboard is built around two hive charts:

1. **15-minute chart** — `readings_15min` for hive temperature (°C), sound level (dB), and colony activity
2. **Daily chart** — `daily_values` for the same three measures

**15-minute hive reading**

```json
{
  "timestamp": "2026-12-19T06:00:00+00:00",
  "hive_temp_c": 24.6,
  "sound_db": 41.4,
  "buzz_hz": 152,
  "activity_level": 12,
  "hive_weight_kg": 31.78
}
```

`activity_level` is a 0–100 colony activity score. `latest.status` may be `calm_cluster`, `active_foraging`, or `elevated_buzz`. If it is omitted, the dashboard infers a status from the latest activity and sound figures.

**Daily hive summary**

```json
{
  "date": "2026-12-19",
  "hive_temp_c_avg": 24.4,
  "hive_temp_c_min": 23.6,
  "hive_temp_c_max": 25.1,
  "sound_db_avg": 44.1,
  "sound_db_max": 48.0,
  "buzz_hz_avg": 158,
  "activity_level_avg": 14,
  "activity_level_max": 26,
  "hive_weight_kg": 31.78
}
```

### Suggested Android append routine

1. Read the current `data.json`.
2. Append one object to each `readings_15min` array (weather station and each hive). Keep only the latest 96 points.
3. Update each `latest` object and `meta.last_updated`.
4. After midnight Europe/London, append one `daily_values` row for the day just ended and keep the last 14–30 days.
5. Commit and push to the GitHub Pages branch.

Units used throughout: temperature °C, humidity %, pressure hPa, wind mph, rainfall mm, sound dB, buzz Hz, hive weight kg.
