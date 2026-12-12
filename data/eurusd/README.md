# EUR/USD historical bars

The yearly JSON files contain EUR/USD only. Each payload has `meta` and `values`; every value has exactly `datetime`, `open`, `high`, `low`, and `close`.

## Conversion

- Source: `HISTDATA_COM_MT_EURUSD_M1YYYY/DAT_MT_EURUSD_M1_YYYY.csv` in the repository root.
- Source timestamps are interpreted as fixed UTC-5 (no daylight-saving adjustment) and converted by adding five hours.
- Repeated source timestamps are sorted and deduplicated; the last source row for a duplicate timestamp is retained.
- Bars are grouped into UTC `:00`/`:30` 30-minute buckets or UTC hourly buckets. Open is the first minute open; high and low are the extrema; close is the last minute close. Empty buckets are not synthesized.
- Output directories and filenames use the UTC year, so a source-year boundary may fall into a different output year.

## Files and n8n

- `YYYY/eurusd_YYYY_30m.json` has `meta.interval: "30min"`.
- `YYYY/eurusd_YYYY_1h.json` has `meta.interval: "1h"`.
- To fetch a file from GitHub, use `https://raw.githubusercontent.com/<OWNER>/<REPOSITORY>/<BRANCH>/data/eurusd/YYYY/eurusd_YYYY_30m.json` (replace `30m` with `1h` for hourly data).
- In n8n, use an HTTP Request node with **Response Format: File**, then Extract From File with the JSON format. For a multi-year backtest, combine the yearly `values` arrays in chronological order and keep the matching `meta` interval and `EUR/USD` symbol.

Each year contains substantially more than the 60-bar minimum warmup for both intervals.
