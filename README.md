# Crypto Perpetual Funding & Spot–Perpetual Basis Relative-Value Research

> **Latest report (Dec 2026):** [PDF, Korean](reports/Crypto_Funding_Basis_Report_KR_202612.pdf)  
> The code and results below are unchanged. The report adds further analysis of the same results.

A cross-asset quantitative research project on crypto perpetual funding carry, spot–perpetual basis, execution costs, market neutrality, regime dependence, and implementation risk.

The project studies a market-neutral relative-value strategy:

- Long Spot
- Short Perpetual Futures
- Equal asset quantity
- Funding carry as the primary economic source of return

The objective is not to optimize a profitable backtest, but to examine whether an observed funding-and-basis edge survives realistic execution costs and remains stable across time and assets.

---

## Research Question

Can persistent positive perpetual funding and positive spot–perpetual basis support an economically viable market-neutral carry strategy after realistic two-leg execution costs?

The research follows:

**Hypothesis → Data → Market Structure → Frozen Signal → Market-Neutral Strategy → Transaction Costs → Historical Evaluation → Risk → Cross-Asset Robustness → Limitations**

---

## Data

**Source:** Binance public market data

**Assets**
- BTCUSDT
- ETHUSDT

**Frequency**
- 1-hour Spot and Perpetual market data
- 8-hour funding events

**Research Period**
- Full sample: 2023-01-01 to 2026-07-31
- Development: 2023-01-01 to 2025-12-31
- Historical Evaluation: 2026-01-01 to 2026-07-31

The project uses:

- Binance Spot hourly klines
- Binance USD-M Perpetual hourly klines
- Binance USD-M funding-rate archives
- Binance Mark Price hourly klines

Known data interruptions are not interpolated or forward-filled. Affected observations are treated conservatively as execution-invalid.

Large raw market-data files are not stored in this repository; the notebook retrieves the required public data programmatically.

---

## Frozen Primary Signal

The strategy specification was developed using BTCUSDT and frozen before the 2026 historical evaluation and ETHUSDT cross-asset test.

The position is active when both conditions hold:

1. Trailing-3 realized funding rate > 0
2. Pre-funding Spot–Perpetual Basis > 0

### Timing

For funding event \(t\):

- Pre-funding basis is measured using the last completed 1-hour bar before the funding event
- Funding information available at event \(t\) is observed
- Position entry or state change occurs at the hourly open one hour later
- The position passes through the next funding event
- P&L is measured through the following hourly open

If the signal remains active across consecutive funding intervals, the existing position is maintained rather than repeatedly closed and reopened.

No signal threshold, timing convention, or cost assumption was modified after observing the historical-evaluation or ETH results.

---

## Portfolio Construction

At each episode entry:

- Initial normalized strategy equity = 1.0
- 50% of current strategy equity is allocated to Spot notional
- The same asset quantity is shorted through the Perpetual contract
- Remaining capital is treated as cash / futures collateral
- Position quantity remains fixed during the episode

The equal-quantity Spot and Perpetual legs are designed to neutralize first-order directional crypto exposure.

---

## Transaction-Cost Assumptions

### Base Cost

- Spot trading fee: 10 bps per transaction
- Perpetual trading fee: 5 bps per transaction
- Spot slippage: 1 bp
- Perpetual slippage: 1 bp
- Taker execution
- No VIP or BNB fee discount

Costs are charged only on actual ENTER and EXIT transactions.

Sensitivity tests also evaluate lower-cost and higher-slippage execution environments.

---

## Main Development Results

| Metric | BTCUSDT | ETHUSDT |
|---|---:|---:|
| Usable observations | 3,285 | 3,285 |
| Primary Signal ON | 18.84% | 20.85% |
| Episodes | 57 | 64 |
| Gross Return | +7.11% | +8.57% |
| Gross Funding P&L | +6.36% | +7.66% |
| Gross Price / Basis P&L | +0.75% | +0.92% |
| Low-Cost Return | +4.09% | +5.15% |
| Base Net Return | -2.81% | -2.62% |
| Stress Return | -5.01% | -5.09% |

The main finding is that **positive gross funding carry existed in both assets, but Base transaction costs were large enough to eliminate the edge.**

---

## Transaction-Cost Sensitivity

![Cross-Asset Transaction Cost Sensitivity](figures/cross_asset_cost_sensitivity.png)

BTC and ETH produced similar economic behavior under the frozen methodology:

- Gross returns were positive
- The strategy remained profitable in the Low-Cost scenario
- Base execution assumptions turned returns negative
- Higher slippage further reduced performance

This suggests that the central constraint was not the absence of gross carry, but the economics of repeatedly executing two legs.

---

## 2026 Historical Evaluation

The frozen methodology was applied to January–July 2026 without re-optimization.

| Metric | BTCUSDT | ETHUSDT |
|---|---:|---:|
| Usable observations | 635 | 635 |
| Trailing-3 Funding > 0 | 68.03% | 63.62% |
| Pre-Funding Basis > 0 | 0.1575% | 0.0000% |
| Primary Signal ON | 0.1575% | 0.0000% |
| Episodes | 1 | 0 |
| Gross Return | +0.0021% | 0.0000% |
| Base Net Return | -0.1692% | 0.0000% |

The strategy did not simply experience a sequence of losing trades.

Instead, the opportunity itself nearly disappeared because **positive pre-funding Spot–Perpetual basis became extremely rare.**

![Cross-Asset Basis Regime](figures/cross_asset_basis_regime.png)

This cross-asset result indicates substantial **regime dependence**.

---

## Market Neutrality

For BTCUSDT Development active intervals:

- Correlation between strategy gross return and BTC Spot return: approximately **-0.12**
- Estimated beta to BTC Spot: approximately **-0.001**

The equal-quantity Spot / Perpetual structure therefore substantially reduced first-order directional BTC exposure.

However, market neutrality does not imply the absence of implementation or margin risk.

---

## Margin-Stress Analysis

Short-Perpetual Maximum Adverse Excursion was evaluated using Binance Mark Price hourly highs.

BTC episode-level results:

- Median short-perpetual MAE: approximately **0.94%**
- 95th percentile MAE: approximately **10.14%**
- Maximum MAE: approximately **45.34%**

The analysis is interpreted only as a **margin-stress proxy**.

It is not an estimate of liquidation probability because exact maintenance-margin tiers, wallet balances, cross-margin mechanics, dynamic collateral management, and liquidation fees are not modeled.

---

## Cross-Asset Robustness

ETHUSDT was used as an out-of-asset robustness test.

The BTC-derived methodology was applied without:

- ETH-specific signal discovery
- Threshold optimization
- Timing modification
- Transaction-cost modification

The similarity of the BTC and ETH Development results supports two simultaneous findings:

1. Positive funding carry was a measurable market-structure phenomenon during 2023–2025.
2. Under regular-user two-leg taker execution assumptions, transaction costs were large enough to eliminate the gross edge.

The 2026 evaluation also showed a similar collapse in positive Spot–Perpetual basis across both assets.

---

## Key Research Finding

This project distinguishes between three different concepts:

**Theoretical carry → Executable net return → Regime stability**

The research finds that:

> **Funding carry existed, execution economics determined whether it was monetizable, and the underlying basis regime was not persistent through time.**

The final result is therefore not presented as a profitable crypto arbitrage strategy.

Instead, the project demonstrates how an apparent market-neutral carry edge can disappear after realistic execution assumptions and how the availability of the opportunity itself can change across market regimes.

---

## Limitations

Important limitations include:

- Hourly Mark Price open is used as a proxy for the exact funding-settlement mark price
- Fees and slippage are scenario assumptions rather than reconstructed order-level executions
- Order-book depth, market impact, queue position, latency, and partial fills are not modeled
- Financing and opportunity cost of idle collateral are not explicitly modeled
- Exact exchange liquidation mechanics are not simulated
- Cross-asset validation is limited to BTCUSDT and ETHUSDT
- Historical funding persistence does not imply a permanently available arbitrage opportunity

---

## Repository Structure

```text
crypto-funding-basis-relative-value/
├── README.md
├── notebooks/
│   └── crypto_funding_basis_research.ipynb
└── figures/
    ├── cross_asset_cost_sensitivity.png
    └── cross_asset_basis_regime.png