# Weekly strategy review — 2026-12-14

_Paper trading only. Hypothetical results; no real orders._

- Equity: **$94,348.38** (week +121.61 / +0.13%, since start -5.65%)
- Max drawdown this week: 0.09%
- Price-change autocorrelation (lag 1): +0.000
- Calibration fit: long beta=0.921 (n=708), short beta=1.035 (n=11565)

## Scorecard

| Strategy | Week P&L | Total P&L | Ret/sleeve | Sharpe | Sortino | Hit | Brier | MaxDD | Score | Alloc |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| event_arb | +0.00 | +0.00 | +0.00% | — | — | — | — | 0.0% | +0.00 | 20.0% → 18.8% |
| ladder_arb | -338.42 | -923.57 | -4.23% | -7.27 | -7.05 | — | — | 9.5% | -0.99 | 8.5% → 9.6% |
| longshot_fade | +356.82 | -737.60 | +4.09% | -0.12 | -0.17 | 100% | 0.332 | 13.0% | +0.66 | 9.2% → 13.5% |
| expiry_convergence | +0.00 | -338.60 | +0.00% | 0.09 | 0.12 | — | 0.097 | 16.7% | +0.01 | 30.0% → 28.4% |
| momentum | +0.00 | -1,863.81 | +0.00% | -5.72 | -5.61 | — | 0.370 | 26.8% | -0.30 | 5.8% → 4.3% |
| mean_reversion | +0.00 | -373.98 | +0.00% | -1.24 | -1.90 | — | 0.098 | 16.4% | -0.12 | 11.4% → 10.1% |
| market_making | +56.07 | -104.43 | +0.66% | -1.48 | -1.83 | 75% | — | 2.1% | -0.02 | 9.0% → 9.3% |
| weather_nws | +0.00 | -1,545.52 | +0.00% | -3.15 | -3.21 | — | 0.165 | 10.4% | -0.30 | 1.0% → 1.0% |

## What changed and why

- **event_arb** allocation 20.0% -> 18.8% (score +0.00, week P&L $+0.00)
- **ladder_arb** allocation 8.5% -> 9.6% (score -0.99, week P&L $-338.42)
- **longshot_fade** allocation 9.2% -> 13.5% (score +0.66, week P&L $+356.82)
- **expiry_convergence** allocation 30.0% -> 28.4% (score +0.01, week P&L $+0.00)
- **momentum** allocation 5.8% -> 4.3% (score -0.30, week P&L $+0.00)
- **mean_reversion** allocation 11.4% -> 10.1% (score -0.12, week P&L $+0.00)
- **expiry_convergence** beta: 1.024 -> 1.035
- **weather_nws** sigma_scale: 1.331 -> 1.464
- **weather_nws** model_weight: 0.2 -> 0.15

## Expiry bucket × take-profit combos (net of all fees)

Main book: net -5.65% (gross -5.17%), fees $482.65, Sharpe -4.06, max DD 6.10%, 125 closed.

| # | Expiry | Exit rule | Net ret | Gross ret | Fees | Saved vs taker | Fill rate | Trades | Closed | Win | MaxDD | Sharpe |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 2–31 days | +25% / −25% SL | -12.43% | -12.16% | $269.14 | $918.55 | 19% | 382 | 319 | 29% | 12.5% | -8.13 |
| 2 | ≤1 day (<48h) | +25% / −25% SL | -12.31% | -12.04% | $277.15 | $855.69 | 6% | 445 | 420 | 21% | 12.8% | -8.15 |
| 3 | ≤1 day (<48h) | +10% | -12.28% | -12.02% | $266.42 | $846.75 | 6% | 447 | 415 | 22% | 12.8% | -8.16 |
| 4 | ≤1 day (<48h) | +25% | -12.28% | -12.02% | $266.42 | $846.75 | 6% | 447 | 415 | 22% | 12.8% | -8.16 |
| 5 | ≤1 day (<48h) | Hold to settle | -12.30% | -12.04% | $264.71 | $846.58 | 6% | 444 | 416 | 22% | 12.8% | -8.20 |
| 6 | ≤1 day (<48h) | +50% | -12.31% | -12.04% | $265.15 | $846.53 | 6% | 445 | 416 | 22% | 12.8% | -8.20 |
| 7 | ≤1 day (<48h) | +100% | -12.30% | -12.04% | $264.77 | $846.57 | 6% | 445 | 417 | 22% | 12.8% | -8.20 |
| 8 | 2–31 days | +10% | -14.99% | -14.88% | $109.96 | $939.32 | 19% | 403 | 325 | 38% | 15.1% | -9.67 |
| 9 | 2–31 days | +100% | -14.99% | -14.87% | $121.16 | $913.92 | 19% | 402 | 335 | 36% | 15.2% | -9.82 |
| 10 | 2–31 days | Hold to settle | -14.53% | -14.40% | $136.39 | $913.98 | 19% | 404 | 339 | 35% | 14.9% | -10.02 |
| 11 | 2–31 days | +50% | -15.33% | -15.24% | $88.82 | $927.09 | 19% | 403 | 334 | 37% | 15.4% | -10.04 |
| 12 | 2–31 days | +25% | -15.34% | -15.25% | $87.96 | $927.47 | 19% | 403 | 333 | 37% | 15.4% | -10.05 |

_* small sample_

Main rules unchanged — top combo `1m|tp25sl25` not adopted: Sharpe edge < 0.5, net return edge < 1.0 pts, drawdown too deep.

## Selectivity: probability-of-profit books (main MIN_POP = 0.65)

| Book | Net ret | Fees | Trades | Closed | Win | Avg POP → hit | MaxDD | Sharpe |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| All trades (no POP filter) | -18.19% | $111.67 | 521 | 392 | 26% | 36% → 18% | 18.2% | -12.58 |
| POP ≥ 0.60 | -4.81% | $44.42 | 59 | 15 | 13% | 69% → 0% | 4.8% | -11.92 |
| POP ≥ 0.70 | -1.68% | $42.25 | 45 | 5 | 40% | 79% → 0% | 1.7% | -9.39 |
| POP ≥ 0.80 | -1.15% | $40.83 | 44 | 4 | 75% | 86% → 50% | 1.2% | -7.72 |

MIN_POP unchanged: POP ≥ 0.60: sample too small.

## Tuning notes

- longshot_fade: min_edge: unchanged (only 4 closed trades)
- longshot_fade: beta 1.0 -> 1.0: refit on 708 settled markets (alpha=-0.235)
- expiry_convergence: min_edge: unchanged (only 0 closed trades)
- expiry_convergence: beta 1.024 -> 1.035: refit on 11565 short-horizon settlements (alpha=-0.002)
- momentum: min_edge: unchanged (only 0 closed trades)
- momentum: kappa 0.05 -> 0.05: pooled lag-1 autocorr of price changes = +0.000
- mean_reversion: min_edge: unchanged (only 0 closed trades)
- mean_reversion: kappa -0.05 -> -0.05: pooled lag-1 autocorr of price changes = +0.000
- weather_nws: min_edge: unchanged (only 0 closed trades)
- weather_nws: sigma_scale -> 1.464: overconfident by 0.19
- weather_nws: model_weight -> 0.15: market Brier 0.138 beat forecast 0.165
