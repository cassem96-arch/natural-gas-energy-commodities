# Natural Gas & Refined Energy Commodities Monitor

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Tracks daily U.S. energy spot benchmarks — Henry Hub natural gas, WTI crude oil, NY Harbor heating oil, Gulf Coast jet fuel, and Mont Belvieu propane — to surface seasonal spikes and cross-fuel divergences.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-15`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-02 to 2026-12-15)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **743 trading days** analyzed (`2024-01-02` to `2026-12-15`), with **0** missing values remaining after cleaning.
- **Henry Hub Natural Gas (`DHHNGSP`)**: latest **$3.29** (+27.52% vs end-2023), currently in **Uptrend**.
- **Period range for Henry Hub Natural Gas**: low of **$1.21** (2024-11-08) to high of **$30.72** (2026-01-23).
- **Unusual-move alerts**: **54** flagged for `DHHNGSP` (|change| > 2x prior 20-period std dev).
- **WTI Crude Oil (`DCOILWTICO`)**: latest **$77.73** (+8.12% since end-2023).
- **NY Harbor Heating Oil (`DHOILNYH`)**: latest **$3.05** (+24.84% since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `DHHNGSP` | Henry Hub Natural Gas | Daily, $/MMBtu | [DHHNGSP](https://fred.stlouisfed.org/series/DHHNGSP) | 2026-12-18 04:46 CT | 1997-01-07 to 2026-12-15 |
| `DCOILWTICO` | WTI Crude Oil | Daily, $/barrel | [DCOILWTICO](https://fred.stlouisfed.org/series/DCOILWTICO) | 2026-12-18 04:46 CT | 1986-01-02 to 2026-12-15 |
| `DHOILNYH` | NY Harbor Heating Oil | Daily, $/gallon | [DHOILNYH](https://fred.stlouisfed.org/series/DHOILNYH) | 2026-12-18 04:46 CT | 1986-06-02 to 2026-12-15 |
| `DJFUELUSGULF` | Gulf Coast Jet Fuel | Daily, $/gallon | [DJFUELUSGULF](https://fred.stlouisfed.org/series/DJFUELUSGULF) | 2026-12-18 04:46 CT | 1990-04-02 to 2026-12-15 |
| `DPROPANEMBTX` | Mont Belvieu Propane | Daily, $/gallon | [DPROPANEMBTX](https://fred.stlouisfed.org/series/DPROPANEMBTX) | 2026-12-18 04:46 CT | 1992-07-09 to 2026-12-15 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `Henry Hub Natural Gas` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
