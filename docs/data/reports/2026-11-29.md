# Weekly strategy review — 2026-11-29

_Paper trading only. Hypothetical results; no real orders._

- Equity: **$94,255.03** (week -695.72 / -0.73%, since start -5.75%)
- Max drawdown this week: 0.34%
- Price-change autocorrelation (lag 1): -0.080
- Calibration fit: long beta=0.954 (n=324), short beta=1.009 (n=7548)

## Scorecard

| Strategy | Week P&L | Total P&L | Ret/sleeve | Sharpe | Sortino | Hit | Brier | MaxDD | Score | Alloc |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| event_arb | +0.00 | +0.00 | +0.00% | — | — | — | — | 0.0% | +0.00 | 13.6% → 18.1% |
| ladder_arb | -33.16 | -25.15 | -0.18% | -2.06 | -2.86 | — | — | 0.4% | -0.24 | 19.1% → 14.5% |
| longshot_fade | -191.73 | -1,512.09 | -2.18% | -7.55 | -8.46 | 67% | 0.434 | 13.0% | -0.71 | 9.3% → 7.6% |
| expiry_convergence | +0.00 | -338.60 | +0.00% | 0.12 | 0.16 | — | 0.097 | 16.7% | +0.01 | 22.9% → 28.9% |
| momentum | -21.24 | -1,863.81 | -0.32% | -7.98 | -7.72 | 0% | 0.370 | 26.8% | -0.36 | 7.0% → 5.0% |
| mean_reversion | -542.98 | -373.98 | -4.01% | -1.70 | -2.61 | 0% | 0.098 | 16.4% | -0.83 | 14.4% → 11.1% |
| market_making | +38.42 | -211.25 | +0.54% | -7.35 | -7.71 | 50% | — | 2.1% | -0.19 | 7.5% → 8.9% |
| weather_nws | -0.06 | -1,545.52 | -0.01% | -4.33 | -4.42 | 0% | 0.165 | 10.4% | -0.30 | 1.0% → 1.0% |

## What changed and why

- **event_arb** allocation 13.6% -> 18.1% (score +0.00, week P&L $+0.00)
- **ladder_arb** allocation 19.1% -> 14.5% (score -0.24, week P&L $-33.16)
- **longshot_fade** allocation 9.3% -> 7.6% (score -0.71, week P&L $-191.73)
- **expiry_convergence** allocation 22.9% -> 28.9% (score +0.01, week P&L $+0.00)
- **momentum** allocation 7.0% -> 5.0% (score -0.36, week P&L $-21.24)
- **mean_reversion** allocation 14.4% -> 11.1% (score -0.84, week P&L $-542.98)
- **market_making** allocation 7.5% -> 8.9% (score -0.19, week P&L $+38.42)
- **longshot_fade** beta: 1.05 -> 1.0
- **expiry_convergence** beta: 1.019 -> 1.009
- **mean_reversion** kappa: -0.136 -> -0.08
- **mean_reversion** min_edge: 0.027 -> 0.0324
- **weather_nws** sigma_scale: 1.1 -> 1.21
- **weather_nws** model_weight: 0.3 -> 0.25

## Expiry bucket × take-profit combos (net of all fees)

Main book: net -5.75% (gross -5.27%), fees $471.06, Sharpe -5.74, max DD 6.10%, 114 closed.

| # | Expiry | Exit rule | Net ret | Gross ret | Fees | Saved vs taker | Fill rate | Trades | Closed | Win | MaxDD | Sharpe |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | >6 months | Hold to settle | -0.34% | -0.34% | $1.21 | $123.29 | 6% | 157 | 131 | 50% | 0.3% | -7.88 |
| 2 | >6 months | +100% | -0.34% | -0.34% | $1.30 | $123.29 | 6% | 157 | 132 | 50% | 0.3% | -7.91 |
| 3 | >6 months | +50% | -0.35% | -0.35% | $2.23 | $123.29 | 6% | 157 | 133 | 50% | 0.4% | -8.12 |
| 4 | ≤1 day (<48h) | +10% | -9.18% | -8.91% | $265.46 | $677.70 | 5% | 298 | 259 | 24% | 9.7% | -8.25 |
| 5 | ≤1 day (<48h) | +25% | -9.18% | -8.91% | $265.46 | $677.70 | 5% | 298 | 259 | 24% | 9.7% | -8.25 |
| 6 | ≤1 day (<48h) | +25% / −25% SL | -9.22% | -8.94% | $272.74 | $686.02 | 6% | 297 | 266 | 23% | 9.7% | -8.25 |
| 7 | ≤1 day (<48h) | Hold to settle | -9.21% | -8.94% | $264.22 | $677.59 | 5% | 296 | 259 | 24% | 9.7% | -8.30 |
| 8 | ≤1 day (<48h) | +50% | -9.21% | -8.95% | $264.60 | $677.56 | 5% | 296 | 259 | 24% | 9.7% | -8.30 |
| 9 | ≤1 day (<48h) | +100% | -9.21% | -8.94% | $264.22 | $677.59 | 5% | 296 | 259 | 24% | 9.7% | -8.30 |
| 10 | >6 months | +10% | -0.38% | -0.37% | $6.83 | $116.52 | 6% | 145 | 126 | 52% | 0.4% | -8.83 |
| 11 | >6 months | +25% | -0.38% | -0.38% | $5.34 | $122.46 | 6% | 155 | 136 | 52% | 0.4% | -8.90 |
| 12 | 2–31 days | +25% / −25% SL | -10.70% | -10.50% | $200.81 | $712.26 | 19% | 236 | 175 | 27% | 10.8% | -9.64 |

_* small sample_

Main rules unchanged — top combo `6m+|hold` not adopted: sample too small, Sharpe edge < 0.5.

## Selectivity: probability-of-profit books (main MIN_POP = 0.65)

| Book | Net ret | Fees | Trades | Closed | Win | Avg POP → hit | MaxDD | Sharpe |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| All trades (no POP filter) | -14.89% | $80.44 | 284 | 167 | 28% | 38% → 23% | 14.9% | -15.81 |
| POP ≥ 0.60 | -3.48% | $32.83 | 34 | 9 | 0% | 71% → 0% | 3.5% | -13.77 |
| POP ≥ 0.70 | -0.88% | $30.66 | 21 | 3 | 0% | 79% → 0% | 0.9% | -8.99 |
| POP ≥ 0.80 | -0.35% | $29.24 | 20 | 2 | 50% | 86% → 50% | 0.5% | -5.10 |

MIN_POP unchanged: All trades (no POP filter): sample too small, POP ≥ 0.60: sample too small.

## Tuning notes

- longshot_fade: min_edge: unchanged (only 3 closed trades)
- longshot_fade: beta 1.05 -> 1.0: refit on 324 settled markets (alpha=-0.059)
- expiry_convergence: min_edge: unchanged (only 0 closed trades)
- expiry_convergence: beta 1.019 -> 1.009: refit on 7548 short-horizon settlements (alpha=0.019)
- momentum: min_edge: unchanged (only 1 closed trades)
- momentum: kappa 0.05 -> 0.05: pooled lag-1 autocorr of price changes = -0.080
- mean_reversion: min_edge 0.027 -> 0.0324: losing week, demand more edge
- mean_reversion: kappa -0.136 -> -0.08: pooled lag-1 autocorr of price changes = -0.080
- weather_nws: min_edge: unchanged (only 2 closed trades)
- weather_nws: sigma_scale -> 1.21: overconfident by 0.19
- weather_nws: model_weight -> 0.25: market Brier 0.138 beat forecast 0.165
