# Market Briefing Memo: Natural Gas & Refined Energy Commodities Monitor

**As of 2026-12-15**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-15**, **Henry Hub Natural Gas (`DHHNGSP`)** stood at **$3.29**, a move of **+27.52%** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **54** unusual-move alerts flagged across the 743-trading day window.

## Current dashboard snapshot

- **Henry Hub Natural Gas (`DHHNGSP`)**: latest **$3.29** (+27.52% since end-2023), range $1.21 to $30.72, currently in **Uptrend** (MA20: $3.08, MA50: $3.00).
- **WTI Crude Oil (`DCOILWTICO`)**: latest **$77.73** (+8.12% since end-2023), range $55.44 to $114.58, currently in **Downtrend** (MA20: $84.00, MA50: $93.09).
- **NY Harbor Heating Oil (`DHOILNYH`)**: latest **$3.05** (+24.84% since end-2023), range $1.59 to $5.16, currently in **Downtrend** (MA20: $3.50, MA50: $4.12).
- **Gulf Coast Jet Fuel (`DJFUELUSGULF`)**: latest **$2.71** (+14.67% since end-2023), range $1.82 to $4.71, currently in **Downtrend** (MA20: $3.21, MA50: $3.89).
- **Mont Belvieu Propane (`DPROPANEMBTX`)**: latest **$0.94** (+33.76% since end-2023), range $0.58 to $1.28, currently in **Downtrend** (MA20: $0.98, MA50: $1.05).

## Extremes and risk alerts

- **Henry Hub Natural Gas period low**: $1.21 on **2024-11-08**.
- **Henry Hub Natural Gas period high**: $30.72 on **2026-01-23**.
- **Regime thresholds (Henry Hub Natural Gas)**: Low <= **2.72**, High > **3.13**.

## What to watch

- Winter/summer weather spikes in Henry Hub natural gas relative to its 50-day moving average.
- Whether jet fuel and heating oil crack margins widen faster than WTI crude.

*Data: Federal Reserve Bank of St. Louis (FRED) series DHHNGSP, DCOILWTICO, DHOILNYH, DJFUELUSGULF, DPROPANEMBTX. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
