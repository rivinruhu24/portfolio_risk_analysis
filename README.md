# Portfolio construction and risk analysis

**Independent investment research · Python, pandas, NumPy and Matplotlib · December 2026**

I evaluated 231 portfolios to assess the stability of a historical Sharpe ratio and the trade-off between growth and protection against drawdowns. I used a hypothetical $10,000 investment and excluded additional cash flows.

[One-page research report](research.pdf) · [Executed Python notebook](analysis.ipynb)

## Main finding

The mix with the highest Sharpe ratio in 2017–2021 held 25% U.S. stocks and 75% bonds. Its Sharpe ratio fell from **1.27 to −0.10** in 2022–2025. A fixed 90/10 portfolio earned a higher compound return in those four years, with a larger peak-to-trough loss.

![Annualized Sharpe ratios of six portfolios across two periods](figures/sharpe.png)

| Portfolio | 2022–2025 compound annual growth | Maximum month-end drawdown | Ending value |
|---|---:|---:|---:|
| VOO only | 11.07% | −23.91% | $15,221 |
| All stocks | 10.19% | −24.70% | $14,745 |
| **90/10** | **9.18%** | **−23.68%** | **$14,207** |
| 80/20 | 8.15% | −22.66% | $13,682 |
| Maximum Sharpe at selection | 2.71% | −16.80% | $11,127 |
| Minimum volatility at selection | −0.14% | −15.50% | $9,945 |

## Allocation and risk

I selected 63% VOO, 27% VXUS and 10% BND for the long-term growth case. This keeps 30% of the equity allocation outside the U.S. and sets aside 10% in investment-grade bonds.

- **Method.** I used 108 monthly total returns from 2017 through 2025, including distributions. The selection period covers 60 months. I kept the target weights fixed when evaluating the following 48 months. The main backtest rebalances monthly and uses BIL as the cash proxy.
- **Constraints.** Each candidate was fully invested with no short positions. Five-percentage-point increments produced 231 combinations of VOO, VXUS and BND. The four fixed benchmarks were evaluated separately.
- **Downside.** In the nine-year sample, raising the bond weight from 10% to 20% reduced the largest month-end loss by 1.02 percentage points. Compound annual growth fell by 1.11 percentage points based on unrounded returns. In a separate stress scenario where stocks lost 40% and bonds lost 10%, the 90/10 mix retained $6,300.
- **ETF selection.** A separate six-portfolio comparison used annual rebalancing from 2021 through 2025. Moving 10 percentage points from VOO to SCHG or QQQM improved annualized performance slightly and deepened the 2022 loss. The notebook also tests VTI in place of VOO and two alternative international weights.

## Reproducibility

The notebook includes the return series, calculations, charts and outputs. The analysis runs offline after dependency installation. The tested environment used Python 3.12. The following command installs the dependencies in an active virtual environment.

```bash
python -m pip install -r requirements.txt
```

The notebook runs from top to bottom with the same Python kernel in VS Code or Jupyter. All inputs are embedded. Assertions check the annual return reconciliation, training and test dates, portfolio weights and number of candidates.

## Data and limitations

The monthly snapshot comes from Lazy Portfolio ETF. The annual sensitivity check uses Total Real Returns with reinvested distributions. The notebook links to each fund series and issuer documentation. Different rounding conventions, providers and rebalancing frequencies can produce different returns for the same period.

The study uses a limited universe of surviving funds, one historical split and month-end prices. The ETF sensitivity check overlaps the test period. The sample omits the 2008 crisis and excludes taxes, trading costs and bid-ask spreads. These are simulated results.
