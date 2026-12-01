---
name: dukascopy-data
description: "Download free historical forex, CFD index, metal and energy prices (ticks or bars) from Dukascopy with the dukascopy-node CLI installed in this repo. Use when the user wants free historical data for backtesting FX/CFD strategies, or wants to compare broker MT5 data against an independent source."
---
# Dukascopy free historical data

`dukascopy-node` (MIT, pinned 1.51.1 in package.json) downloads Dukascopy's free public datafeed.

## Command

```bash
npx dukascopy-node -i <instrument> -from YYYY-MM-DD -to YYYY-MM-DD -t <tf> -v -f csv \
  -dir data/raw/dukascopy -ch -chpath data/.dukascopy-cache
```

- `-t`: `tick`, `s1`, `m1`, `m5`, `m15`, `m30`, `h1`, `h4`, `d1`, `mn1`
- `-p bid|ask`: Dukascopy stores BID and ASK separately. For spread-aware backtests download both and join on timestamp.
- `-v` includes volume. `-ch` caches raw files so re-runs don't re-download.
- Instrument ids are lowercase Dukascopy codes, e.g. `eurusd`, `gbpusd`, `usdjpy`, `xauusd`, `xagusd`, `usa500idxusd` (S&P 500 CFD), `usatechidxusd` (Nasdaq 100 CFD), `deuidxeur` (DAX), `lightcmdusd` (WTI). If unsure, run a short date range first.
- Ready-made: `npm run data:ejemplo:eurusd-m1`, `npm run data:ejemplo:xauusd-tick`.

## Rules

- Timestamps are UTC (`-utc 0` default). MT5 broker data is in broker server time — convert before comparing (see `ml4t-calendar-ops`).
- Tick data is large: request days/weeks, not years, at a time. Be polite: keep the default batch pause; on HTTP 429 the CLI retries.
- `data/` is git-ignored. Convert CSV to Parquet for analysis (`polars`, `optimizing-parquet-storage`) and validate with `ml4t-validate-data`.
- Dukascopy is an ECN bank feed, not your broker: spreads, swaps and session gaps differ from your CFD broker. Use it for long history; use `mt5cli` for your broker's real prices.
- `--waf-mode auto` may launch a headless Chromium only if Dukascopy's firewall blocks plain requests; it needs `npx dukascopy-node --install-browser` once. Leave it off unless downloads fail with a WAF error.
- Do not commit downloaded data.
