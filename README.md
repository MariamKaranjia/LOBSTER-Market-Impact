# LOBSTER Market Impact Research

## Project Overview

This project investigates the relationship between order flow imbalance and short-term stock price movements using high-frequency limit order book data from LOBSTER.

The research focuses on reconstructing order book information, processing high-frequency trading activity into minute-level observations, and estimating the relationship between signed trading activity and next-minute returns.

**Research Supervisor:** Professor Tucker Balch  
**Institution:** Emory University, Goizueta Business School

## Dataset

- **Source:** LOBSTER high-frequency market data
- **Period:** June 30, 2025 – June 30, 2026
- **Coverage:** 252 trading days per stock
- **Frequency:** One-minute observations
- **Trading session:** 390 minutes per day
- **Processed observations:** 98,280 per stock
- **Stocks analyzed:** 12

### Stock Universe

| Ticker | Company |
|---|---|
| AXP | American Express |
| BA | Boeing |
| CAT | Caterpillar |
| CRM | Salesforce |
| CSCO | Cisco Systems |
| CVX | Chevron |
| GS | Goldman Sachs |
| HD | Home Depot |
| HON | Honeywell |
| IBM | IBM |
| MMM | 3M |
| VZ | Verizon |

## Methodology

### 1. Data Processing

The Python processing pipeline:

- Reads daily LOBSTER message files.
- Reconstructs the visible limit order book.
- Extracts best bid and best ask prices.
- Calculates executed trading volume and signed volume.
- Aggregates trading activity into one-minute intervals.
- Constructs normalized trade-flow imbalance and return variables.

### 2. Market Impact Regression

The primary regression examines the relationship between normalized trade-flow imbalance and next-minute returns:

**Next-Minute Return (bps) = α + β × Normalized Trade-Flow Imbalance + ε**

The coefficient β measures the estimated association between trading imbalance and subsequent short-term price movements.

### 3. Robustness Analysis

Robustness checks include:

- Newey–West heteroskedasticity and autocorrelation-consistent (HAC) standard errors.
- Outlier-trimmed regressions excluding the most extreme 1% of returns.
- Comparison of original and trimmed coefficients across all 12 stocks.

## Research Results

All 12 analyzed stocks exhibit positive estimated market-impact coefficients.

| Ticker | Coefficient (bps) |
|---|---:|
| CSCO | 3.5093 |
| CRM | 2.8613 |
| CVX | 2.4085 |
| BA | 2.3373 |
| IBM | 2.3057 |
| VZ | 2.2019 |
| CAT | 2.0013 |
| GS | 1.8619 |
| HD | 1.6677 |
| HON | 1.6257 |
| AXP | 1.5885 |
| MMM | 1.4590 |

### Key Findings

1. All 12 original regression coefficients are positive and statistically significant at the 5% level.
2. All 12 coefficients remain positive after outlier trimming.
3. Estimated coefficients decrease after trimming, suggesting that extreme returns contribute to measured impact magnitude.
4. The explanatory power of individual regressions is relatively modest, with R-squared values of approximately 1.5%–4.3%.

These results establish a consistent positive relationship between normalized trading imbalance and next-minute returns across the analyzed stocks. They do not, by themselves, establish causality.

## Repository Structure

```text
LOBSTER-Market-Impact/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   └── 02_batch2_processing.ipynb
├── src/
│   └── lobster_pipeline.py
├── results/
│   ├── 12_stock_research_summary.csv
│   ├── 12_stock_robustness_comparison.png
│   ├── all_12_market_impact_results.csv
│   └── all_12_market_impact_comparison.png
└── README.md
```

Additional regression tables and robustness outputs are available in the `results/` directory.

## Data Availability

Raw LOBSTER data is proprietary and is not included in this public repository. Access to the original data requires appropriate authorization and licensing.

## Future Research

- Extend the analysis to additional Dow Jones constituents.
- Examine nonlinear relationships between order flow and returns.
- Compare market impact across stocks with different liquidity characteristics.
- Evaluate predictive performance and alternative model specifications.
## Market Impact Persistence Analysis — December 2026

### Research Extension

This analysis extends the initial next-minute market impact framework to investigate the persistence of signed trade-flow imbalance across multiple prediction horizons.

### Methodology

- 12 stocks: AXP, BA, CAT, CRM, CSCO, CVX, GS, HD, HON, IBM, MMM, and VZ.
- Six prediction horizons: 1, 2, 5, 10, 15, and 30 minutes.
- 72 OLS regression models.
- Normalized signed trade-flow imbalance as the explanatory variable.
- Cumulative forward midpoint returns measured in basis points.
- Newey–West HAC standard errors.
- Forward returns restricted to the same trading session.

### Preliminary Findings

The estimated relationship between trade-flow imbalance and future returns varies across stocks and prediction horizons. Some stocks exhibit persistent positive coefficients, while others demonstrate declining coefficients or potential reversals at longer horizons.

These preliminary findings motivate further investigation into stock-specific liquidity characteristics and market impact persistence.

### Visualizations

![Market Impact Persistence](results/market_impact_persistence.png)

![Market Impact Horizon Heatmap](results/market_impact_horizon_heatmap.png)

### Research Outputs

- `notebooks/05_market_impact_persistence.ipynb`
- `results/12_stock_horizon_regression_summary.csv`
- `results/market_impact_persistence.png`
- `results/market_impact_horizon_heatmap.png`

### Next Steps

- Validate statistical significance and robustness across prediction horizons.
- Complete event-based Order Flow Imbalance implementation.
- Estimate Kyle's Lambda across stocks.
- Investigate liquidity and market impact relationships.
- Conduct out-of-sample predictive validation.
## Event-Based Order Flow Imbalance — December 17, 2026

Extended the market impact framework from executed
trade-flow imbalance to event-based order flow
imbalance (OFI) using reconstructed best bid and
ask prices and queue sizes.

### Research Extensions

- Event-level order book reconstruction
- Minute-level OFI aggregation
- Single-day and multi-day regression comparisons
- Five-stock pilot: AXP, BA, CAT, CRM, and CVX
- Daily robustness and outlier sensitivity tests
- Empirical Kyle's Lambda estimation
- Depth-adjusted OFI models
- Linear, square-root, and cube-root impact models
- Chronological out-of-sample validation

### Preliminary Findings

Event-based OFI demonstrated higher contemporaneous
explanatory power than executed trade imbalance
across all five stocks in the pilot sample.

The improvement in next-minute return prediction
was considerably weaker.

### Next Steps

- Independently validate order book reconstruction
- Investigate unusually large CVX results
- Review robustness and statistical significance
- Refine statistical inference
- Extend analysis across the full trading year
- Conduct rolling out-of-sample validation
- Prepare the research manuscript
## December 17, 2026 — Expanded Event-Based OFI Analysis

### Research Expansion

The event-based Order Flow Imbalance (OFI) analytical framework has been expanded from five stocks to twelve stocks:

AXP, BA, CAT, CRM, CSCO, CVX, GS, HD, HON, IBM, MMM, and VZ.

### Dataset Scope

- 12 Dow Jones Industrial Average constituents
- 10 trading days per stock
- Target sample of 120 stock-days
- Maximum of 46,800 minute-level observations before trading-calendar adjustments and data-quality exclusions

### Analytical Framework

The expanded research framework includes:

1. Event-level order-book reconstruction and OFI calculation
2. Contemporaneous market impact regressions
3. Next-minute return predictability
4. Cross-stock OFI and executed trade imbalance comparisons
5. Daily robustness analysis
6. Outlier sensitivity analysis
7. Empirical Kyle's Lambda estimation
8. Depth-adjusted OFI models
9. Linear, square-root, and cube-root market impact specifications
10. Chronological out-of-sample predictive validation
11. Multivariate market impact regressions
12. Incremental explanatory contribution of OFI
13. Intraday liquidity and volatility analysis
14. Trading-calendar-adjusted coverage analysis
15. Order-book reconstruction and data-quality diagnostics

### Research Outputs

The analytical pipeline generates regression summaries, comparative visualizations, robustness tests, predictive performance metrics, and a consolidated master research summary.

### Current Research Status

The 12-stock pilot analytical framework has been implemented. Numerical results and reconstruction diagnostics remain subject to verification before full-year processing.

### Next Steps

- Complete reconstruction and data-quality validation.
- Expand event-based OFI processing to the full annual dataset.
- Implement checkpointing for large-scale data processing.
- Conduct rolling out-of-sample validation.
- Generate final empirical results.
- Prepare the research manuscript.

### Data Availability

Proprietary LOBSTER source data are excluded from the public repository. Redistribution of derived research outputs is subject to applicable data licensing restrictions.