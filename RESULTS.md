# RESULTS: Natural Gas & Refined Energy Commodities Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-02 to 2026-12-15** (743 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **858**
- Holiday / all-missing rows dropped: **32**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **31**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **743**

## Period summary (2024-01-02 to 2026-12-15)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Henry Hub Natural Gas (`DHHNGSP`) | $2.58 | $3.29 | +27.52% | $1.21 (2024-11-08) | $30.72 (2026-01-23) | 54 | Uptrend |
| WTI Crude Oil (`DCOILWTICO`) | $71.89 | $77.73 | +8.12% | $55.44 (2025-12-16) | $114.58 (2026-04-07) | 50 | Downtrend |
| NY Harbor Heating Oil (`DHOILNYH`) | $2.44 | $3.05 | +24.84% | $1.59 (2024-09-13) | $5.16 (2026-09-15) | 45 | Downtrend |
| Gulf Coast Jet Fuel (`DJFUELUSGULF`) | $2.37 | $2.71 | +14.67% | $1.82 (2025-05-07) | $4.71 (2026-09-15) | 50 | Downtrend |
| Mont Belvieu Propane (`DPROPANEMBTX`) | $0.70 | $0.94 | +33.76% | $0.58 (2025-11-06) | $1.28 (2026-10-30) | 69 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Henry Hub Natural Gas | 2024 | 252 | $2.58 | $3.40 | +31.78% | 19 | 10 | 9 |
| Henry Hub Natural Gas | 2025 | 251 | $3.40 | $4.00 | +17.65% | 15 | 11 | 4 |
| Henry Hub Natural Gas | 2026 | 240 | $4.00 | $3.29 | -17.75% | 20 | 10 | 10 |
| WTI Crude Oil | 2024 | 252 | $71.89 | $72.44 | +0.77% | 13 | 6 | 7 |
| WTI Crude Oil | 2025 | 251 | $72.44 | $57.26 | -20.96% | 16 | 8 | 8 |
| WTI Crude Oil | 2026 | 240 | $57.26 | $77.73 | +35.75% | 21 | 10 | 11 |
| NY Harbor Heating Oil | 2024 | 252 | $2.44 | $2.24 | -8.39% | 13 | 7 | 6 |
| NY Harbor Heating Oil | 2025 | 251 | $2.24 | $2.01 | -10.41% | 18 | 11 | 7 |
| NY Harbor Heating Oil | 2026 | 240 | $2.01 | $3.05 | +52.09% | 14 | 8 | 6 |
| Gulf Coast Jet Fuel | 2024 | 252 | $2.37 | $2.23 | -5.79% | 18 | 9 | 9 |
| Gulf Coast Jet Fuel | 2025 | 251 | $2.23 | $1.91 | -14.23% | 17 | 9 | 8 |
| Gulf Coast Jet Fuel | 2026 | 240 | $1.91 | $2.71 | +41.92% | 15 | 7 | 8 |
| Mont Belvieu Propane | 2024 | 252 | $0.70 | $0.81 | +16.60% | 24 | 11 | 13 |
| Mont Belvieu Propane | 2025 | 251 | $0.81 | $0.61 | -25.15% | 24 | 14 | 10 |
| Mont Belvieu Propane | 2026 | 240 | $0.61 | $0.94 | +53.28% | 21 | 14 | 7 |

## Regime analysis (Henry Hub Natural Gas terciles)

Tercile cut points computed from `DHHNGSP` over the analysis window: Low <= **2.72**, Medium, High > **3.13**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Henry Hub Natural Gas | Low | 249 | $2.09 | -0.22% | +5.67% | 20 | 8.0% |
| Henry Hub Natural Gas | Medium | 254 | $2.94 | -0.26% | +3.67% | 17 | 6.7% |
| Henry Hub Natural Gas | High | 240 | $4.09 | +3.53% | +9.34% | 17 | 7.1% |
| WTI Crude Oil | Low | 249 | $79.46 | -0.06% | +1.71% | 16 | 6.4% |
| WTI Crude Oil | Medium | 254 | $78.92 | +0.33% | +2.23% | 18 | 7.1% |
| WTI Crude Oil | High | 240 | $69.89 | -0.14% | +1.66% | 16 | 6.7% |
| NY Harbor Heating Oil | Low | 249 | $2.52 | -0.10% | +1.86% | 17 | 6.8% |
| NY Harbor Heating Oil | Medium | 254 | $3.08 | +0.30% | +2.14% | 10 | 3.9% |
| NY Harbor Heating Oil | High | 240 | $2.53 | +0.00% | +1.86% | 18 | 7.5% |
| Gulf Coast Jet Fuel | Low | 249 | $2.55 | -0.08% | +1.83% | 20 | 8.0% |
| Gulf Coast Jet Fuel | Medium | 254 | $2.94 | +0.30% | +2.41% | 13 | 5.1% |
| Gulf Coast Jet Fuel | High | 240 | $2.42 | -0.04% | +2.07% | 17 | 7.1% |
| Mont Belvieu Propane | Low | 249 | $0.79 | -0.04% | +1.89% | 21 | 8.4% |
| Mont Belvieu Propane | Medium | 254 | $0.76 | +0.18% | +2.15% | 20 | 7.9% |
| Mont Belvieu Propane | High | 240 | $0.77 | +0.14% | +2.07% | 28 | 11.7% |
