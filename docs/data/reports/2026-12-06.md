# Weekly strategy review — 2026-12-06

_Paper trading only. Hypothetical results; no real orders._

- Equity: **$94,226.77** (week -28.26 / -0.03%, since start -5.77%)
- Max drawdown this week: 0.24%
- Price-change autocorrelation (lag 1): +0.003
- Calibration fit: long beta=0.908 (n=555), short beta=1.024 (n=9682)

## Scorecard

| Strategy | Week P&L | Total P&L | Ret/sleeve | Sharpe | Sortino | Hit | Brier | MaxDD | Score | Alloc |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| event_arb | +0.00 | +0.00 | +0.00% | — | — | — | — | 0.0% | +0.00 | 18.1% → 20.0% |
| ladder_arb | -560.00 | -585.15 | -4.11% | -6.13 | -6.03 | — | — | 6.0% | -0.98 | 14.5% → 8.5% |
| longshot_fade | +417.67 | -1,094.42 | +5.85% | -2.12 | -2.76 | 0% | 0.507 | 13.0% | +0.61 | 7.6% → 9.2% |
| expiry_convergence | +0.00 | -338.60 | +0.00% | 0.10 | 0.13 | — | 0.097 | 16.7% | +0.01 | 28.9% → 30.0% |
| momentum | +0.00 | -1,863.81 | +0.00% | -6.42 | -6.27 | — | 0.370 | 26.8% | -0.30 | 5.0% → 5.8% |
| mean_reversion | +0.00 | -373.98 | +0.00% | -1.39 | -2.12 | — | 0.098 | 16.4% | -0.14 | 11.1% → 11.4% |
| market_making | +50.75 | -160.50 | +0.61% | -3.60 | -4.23 | 100% | — | 2.1% | -0.18 | 8.9% → 9.0% |
| weather_nws | +0.00 | -1,545.52 | +0.00% | -3.52 | -3.59 | — | 0.165 | 10.4% | -0.30 | 1.0% → 1.0% |

## What changed and why

- **event_arb** allocation 18.1% -> 20.0% (score +0.00, week P&L $+0.00)
- **ladder_arb** allocation 14.5% -> 8.5% (score -0.98, week P&L $-560.00)
- **longshot_fade** allocation 7.6% -> 9.2% (score +0.61, week P&L $+417.67)
- **expiry_convergence** allocation 28.9% -> 30.0% (score +0.01, week P&L $+0.00)
- **momentum** allocation 5.0% -> 5.8% (score -0.30, week P&L $+0.00)
- **expiry_convergence** beta: 1.009 -> 1.024
- **mean_reversion** kappa: -0.08 -> -0.05
- **weather_nws** sigma_scale: 1.21 -> 1.331
- **weather_nws** model_weight: 0.25 -> 0.2

## Expiry bucket × take-profit combos (net of all fees)

Main book: net -5.77% (gross -5.30%), fees $476.47, Sharpe -4.66, max DD 6.10%, 117 closed.

| # | Expiry | Exit rule | Net ret | Gross ret | Fees | Saved vs taker | Fill rate | Trades | Closed | Win | MaxDD | Sharpe |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | ≤1 day (<48h) | +10% | -10.58% | -10.31% | $266.04 | $758.43 | 6% | 369 | 325 | 23% | 11.1% | -7.79 |
| 2 | ≤1 day (<48h) | +25% | -10.58% | -10.31% | $266.04 | $758.43 | 6% | 369 | 325 | 23% | 11.1% | -7.79 |
| 3 | ≤1 day (<48h) | +25% / −25% SL | -10.64% | -10.37% | $275.12 | $769.82 | 6% | 369 | 331 | 22% | 11.1% | -7.80 |
| 4 | ≤1 day (<48h) | Hold to settle | -10.59% | -10.33% | $264.71 | $757.91 | 6% | 366 | 326 | 23% | 11.1% | -7.82 |
| 5 | ≤1 day (<48h) | +50% | -10.61% | -10.34% | $265.11 | $758.26 | 6% | 367 | 325 | 23% | 11.1% | -7.83 |
| 6 | ≤1 day (<48h) | +100% | -10.60% | -10.34% | $264.73 | $758.30 | 6% | 367 | 326 | 23% | 11.1% | -7.83 |
| 7 | 2–31 days | +25% / −25% SL | -11.51% | -11.27% | $231.70 | $758.83 | 18% | 277 | 228 | 28% | 11.6% | -8.38 |
| 8 | >6 months | Hold to settle | -0.61% | -0.61% | $1.84 | $195.37 | 6% | 240 | 244 | 49% | 0.6% | -8.78 |
| 9 | >6 months | +100% | -0.61% | -0.61% | $1.93 | $195.37 | 6% | 240 | 245 | 49% | 0.6% | -8.81 |
| 10 | >6 months | +50% | -0.62% | -0.62% | $2.86 | $195.65 | 6% | 240 | 248 | 50% | 0.6% | -8.92 |
| 11 | >6 months | +10% | -0.63% | -0.63% | $7.78 | $184.74 | 6% | 224 | 231 | 51% | 0.6% | -9.20 |
| 12 | >6 months | +25% | -0.65% | -0.65% | $6.27 | $194.57 | 6% | 237 | 245 | 51% | 0.7% | -9.41 |

_* small sample_

Main rules unchanged — top combo `1d|tp10` not adopted: Sharpe edge < 0.5, net return edge < 1.0 pts.

## Selectivity: probability-of-profit books (main MIN_POP = 0.65)

| Book | Net ret | Fees | Trades | Closed | Win | Avg POP → hit | MaxDD | Sharpe |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| All trades (no POP filter) | -16.39% | $104.07 | 369 | 258 | 24% | 37% → 20% | 16.4% | -12.92 |
| POP ≥ 0.60 | -4.52% | $38.24 | 51 | 13 | 0% | 69% → 0% | 4.5% | -13.19 |
| POP ≥ 0.70 | -1.39% | $36.07 | 37 | 3 | 0% | 79% → 0% | 1.4% | -9.43 |
| POP ≥ 0.80 | -0.86% | $34.65 | 36 | 2 | 50% | 86% → 50% | 0.9% | -7.23 |

MIN_POP unchanged: POP ≥ 0.60: sample too small.

## Tuning notes

- longshot_fade: min_edge: unchanged (only 2 closed trades)
- longshot_fade: beta 1.0 -> 1.0: refit on 555 settled markets (alpha=-0.176)
- expiry_convergence: min_edge: unchanged (only 0 closed trades)
- expiry_convergence: beta 1.009 -> 1.024: refit on 9682 short-horizon settlements (alpha=0.006)
- momentum: min_edge: unchanged (only 0 closed trades)
- momentum: kappa 0.05 -> 0.05: pooled lag-1 autocorr of price changes = +0.003
- mean_reversion: min_edge: unchanged (only 0 closed trades)
- mean_reversion: kappa -0.08 -> -0.05: pooled lag-1 autocorr of price changes = +0.003
- weather_nws: min_edge: unchanged (only 0 closed trades)
- weather_nws: sigma_scale -> 1.331: overconfident by 0.19
- weather_nws: model_weight -> 0.2: market Brier 0.138 beat forecast 0.165
