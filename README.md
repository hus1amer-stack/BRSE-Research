# BRSE Research

Independent quantitative research on deterministic market-state modeling, systematic exposure management, and rule-based strategy evaluation.

This repository serves as the public research index for the **BodyRange State Engine (BRSE)** research program developed by **Hussein Amer Abdulazeez**.

The repository documents published research outputs, research scope, and methodological direction.  
Core implementation code, exact signal predicates, internal state-transition logic, and proprietary strategy mechanics are intentionally not publicly disclosed.

---

## About BRSE

The **BodyRange State Engine (BRSE)** is a deterministic market-state framework designed to study systematic market exposure using structured candle relationships rather than conventional technical indicators.

The research focuses on converting market-structure hypotheses into explicit computational rules and evaluating their behavior under controlled historical experiments.

Key research themes include:

- Deterministic market-state modeling
- Systematic exposure management
- Indicator-free price-structure analysis
- Heikin-Ashi and Japanese candle representations
- Structural boundary definitions
- Multi-asset and multi-timeframe evaluation
- Backtesting and strategy diagnostics
- Comparative model evaluation

---

## Research Series

### 1. The BodyRange State Engine: A Weekly Indicator-Free Framework for Bitcoin Exposure Management

Introduces the original BRSE framework and evaluates a deterministic body-range architecture for systematic Bitcoin exposure management using weekly market data.

**Asset:** Bitcoin  
**Timeframe:** Weekly  
**Research focus:** Baseline BRSE architecture and deterministic body-defined market states

**Zenodo DOI:**  
https://doi.org/10.5281/zenodo.21827663

---

### 2. BRSE Across Weekly Candle Representations: A Comparative Evaluation of Japanese and Heikin-Ashi Implementations for Bitcoin Exposure Management

Extends the original BRSE study by holding the underlying framework constant while comparing its behavior across Japanese and Heikin-Ashi candle representations.

The study examines how market representation alone can affect strategy behavior and historical performance.

**Asset:** Bitcoin  
**Timeframe:** Weekly  
**Research focus:** Candle representation and controlled comparative evaluation

**Zenodo DOI:**  
https://doi.org/10.5281/zenodo.21827828

---

### 3. Extending the BRSE with Wick-Defined Structural Boundaries: A Four-Hour Gold Evaluation

Examines a structural extension of BRSE in which wick-defined boundaries are evaluated against the original body-defined architecture.

The study applies the framework to four-hour Gold data and compares the resulting differences in trade frequency, return characteristics, drawdown, profit factor, expected payoff, win rate, and Sharpe ratio.

**Asset:** Gold  
**Timeframe:** Four-hour  
**Research focus:** Structural boundary definition and cross-asset extension

**Zenodo:** Published August 2026

---

## Research Evolution

```text
Original BRSE
    │
    ├── Body-defined structural architecture
    │
    ▼
Candle Representation Study
    │
    ├── Japanese candles
    └── Heikin-Ashi candles
    │
    ▼
BRSE Wick-Boundary Extension
    │
    └── Gold H4 structural evaluation


    The purpose of the research series is not to identify a single universally dominant strategy configuration.

Instead, the work studies how explicit structural choices affect the behavior of a deterministic market-state engine across different representations, assets, timeframes, and historical regimes.

Research Methodology

The BRSE research workflow follows a systematic process:

Define a market-structure hypothesis.
Convert the hypothesis into deterministic computational rules.
Implement the research model in code.
Validate signal and state behavior.
Perform historical evaluation under explicitly defined assumptions.
Compare variants using common datasets and evaluation windows.
Report both favorable and unfavorable results.
Preserve exact proprietary implementation details where appropriate.

Evaluation metrics used across the research program include:

Total return
Net profit and loss
Maximum drawdown
Profit factor
Expected payoff
Sharpe ratio
Win rate
Trade frequency
Exposure behavior
Implementation

The BRSE research program includes private research implementations used for signal generation, strategy testing, diagnostic analysis, and comparative evaluation.

Technologies used across the broader research workflow include:

Python
Pine Script
TradingView
Git / GitHub
Historical market-data analysis
Quantitative performance evaluation
Rule-based backtesting
Proprietary Research Notice

The following materials are not publicly disclosed:

Core BRSE source code
Exact state-transition logic
Exact signal-generation predicates
Internal range construction rules
Reset and invalidation mechanics
Proprietary implementation annotations
Private research tests and strategy variants

Published papers intentionally provide enough information to communicate the research contribution and empirical findings while preserving proprietary implementation details.

Research Philosophy

The primary objective of this research program is to evaluate market hypotheses as reproducible computational systems rather than discretionary chart interpretations.

A research result is not considered valuable solely because it produces a high historical return.

Equal importance is placed on:

model transparency,
deterministic behavior,
comparative testing,
regime dependence,
drawdown,
transaction-path efficiency,
robustness,
and the ability to reproduce experimental results.
Current Research Direction

Ongoing work focuses on expanding the BRSE research program through:

robustness testing,
out-of-sample evaluation,
walk-forward analysis,
transaction-cost modeling,
cross-asset testing,
multi-timeframe validation,
sensitivity analysis,
and deeper examination of structural market-state definitions.
Author

Hussein Amer Abdulazeez
Independent Quantitative Researcher
Creator and Lead Developer of the BodyRange State Engine (BRSE)

ORCID:
https://orcid.org/0009-0002-0607-6500

Research profile:
Zenodo publications and additional research links are available through the author's public research records.

Disclaimer

This repository and the associated publications are provided for research and educational purposes only.

They do not constitute investment advice, financial advice, or a recommendation to buy or sell any financial instrument.

Historical results do not guarantee future performance.

© 2026 Hussein Amer Abdulazeez