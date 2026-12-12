# EUR/USD historical bars

The full 2020–2025 history is available in one file per interval:

- [`eurusd_1h.json`](./eurusd_1h.json) — hourly bars, `meta.interval` is `1h`.
- [`eurusd_30m.json`](./eurusd_30m.json) — 30-minute bars, `meta.interval` is `30min`.

Each file is an n8n-ready JSON payload:

```json
{
  "meta": {
    "symbol": "EUR/USD",
    "interval": "1h",
    "timezone": "UTC"
  },
  "values": [
    {
      "datetime": "2020-01-01 22:00:00",
      "open": 1.1212,
      "high": 1.12166,
      "low": 1.12106,
      "close": 1.12143
    }
  ]
}
```

The 30-minute file uses `"interval": "30min"` and the same bar schema. Timestamps use UTC `YYYY-MM-DD HH:MM:SS`; bars are sorted oldest to newest with duplicate timestamps removed. Each payload contains well over 60 warmup bars.

## Use in n8n

After pushing this repository, copy the matching raw URL into an HTTP Request node. Replace `<OWNER>`, `<REPOSITORY>`, and `<BRANCH>` with the GitHub owner, repository name, and branch:

- Hourly: `https://raw.githubusercontent.com/<OWNER>/<REPOSITORY>/<BRANCH>/data/eurusd/eurusd_1h.json`
- 30-minute: `https://raw.githubusercontent.com/<OWNER>/<REPOSITORY>/<BRANCH>/data/eurusd/eurusd_30m.json`

Configure HTTP Request **Response Format** as **File**, then connect it to **Extract From File** with **Input Binary Field** set to the HTTP Request binary property (normally `data`) and **File Type** set to **JSON**. The extracted JSON retains the `meta` and `values` structure. Use the hourly URL for the `1h` backtest input and the 30-minute URL for the `30min` input; both datasets are EUR/USD only.

## Data preparation

Source M1 CSVs are `HISTDATA_COM_MT_EURUSD_M1YYYY/DAT_MT_EURUSD_M1_YYYY.csv` in the repository root. Their timestamps are interpreted as fixed UTC-5, without daylight-saving adjustment, and converted by adding five hours. Rows are sorted and repeated timestamps are deduplicated, keeping the last source row. OHLC bars use the first minute open, highest minute high, lowest minute low, and last minute close for each UTC-aligned bucket. Empty buckets are not synthesized.
