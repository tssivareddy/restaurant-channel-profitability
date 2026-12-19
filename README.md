# Channel Profitability & Revenue Sustainability in a Multi-Channel Restaurant

A small independent UK restaurant sells through in-venue collection, its own website,
and delivery aggregators (JustEat, Deliveroo). Aggregator share of digital revenue rose
from about 56% to about 80% between 2023 and 2025. This project asks whether that shift is
sustainable for the business.

## Questions
- Do delivery and collection differ in gross and net contribution margin?
- Is channel or menu category the real driver of profitability?
- Does aggregator reliance generate new revenue, or cannibalise existing demand?
- How does margin hold up if platform commissions rise?

## Headline findings
- **Gross margins are the same across channels** (about 65%; t-test p = 0.234, Cohen's d = 0.04).
  After the 14% blended commission, delivery net margin falls to about 51%.
- **Per-order net contribution** falls from about £6.43 (collection) to about £4.32 (delivery),
  helped by a lower delivery AOV (£8.48 vs £9.89).
- **Two-way ANOVA:** menu category is significant (F = 27.18, p < 0.0001); channel and the
  interaction are not.
- **Platform dependency:** delivery share has no significant effect on revenue growth in the
  contemporaneous, lagged or log-linear specifications (p = 0.796, 0.261, 0.934).
- **Revenue dynamics:** the monthly revenue series is non-stationary (ADF p = 0.633) and stationary after
  first differencing, giving d = 1. An ARIMA(0,1,1) fits with MA(1) = -0.4947, so one-off shocks fade within
  about a month. The Holt linear trend still projects a continued decline.
- **Commission stress test:** moving from 14% to 25% cuts simulated delivery profit from
  about £14.3k to about £11.2k on unchanged sales, against fixed costs of 44% of revenue.

## Selected figures

| Gross vs net margin by channel | Commission stress test |
|---|---|
| ![Gross vs net CM](figures/cm_gross_vs_net.png) | ![Delivery CM vs commission](figures/delivery_cm_vs_commission_rate.png) |

| Digital revenue by source | P&L waterfall |
|---|---|
| ![Digital revenue by source](figures/digital_revenue_by_source.png) | ![P&L waterfall](figures/pnl_waterfall.png) |

All charts are in [`figures/`](figures/).

## Methods
Descriptive statistics, independent-samples t-test with Cohen's d, two-way ANOVA, OLS growth
regressions, ARIMA(0,1,1) and Holt linear trend forecasting, and a
deterministic commission and delivery-mix scenario simulation.

## Limitations
- `CM_pct` is nearly constant (64.8% to 65.3%) because the dataset uses a flat cost model, so the
  t-test and ANOVA on margin reflect cost modelling more than true item-level variation.
- Commission data exists only at P&L level, not per order.
- The delivery-share regressions are descriptive and carry endogeneity risk, since revenue sits in
  the denominator of delivery share.
- Sundays contain no records, so it is unclear whether the venue closes or the data is missing.

## Repository layout
```
notebooks/Analysis.ipynb          regressions, ANOVA, ARIMA, Holt forecast
figures/                          charts used in the report and slides
docs/channel_profitability_report.pdf        full written report
docs/channel_profitability_presentation.pdf  presentation slides
data/                             see data/README.md for how to obtain the data
```

## Running the notebook
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Analysis.ipynb
```

## Data source and licence
Kaggle dataset linked above, used under Kaggle's terms. The data is anonymised and not
redistributed here.

## Author
Samba Siva Reddy T
