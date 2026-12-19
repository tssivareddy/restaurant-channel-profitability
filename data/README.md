# Data

The data is not included in this repo. It comes from the public Kaggle dataset
[UK Small Restaurant Multi-Channel Data](https://www.kaggle.com/datasets/omotayokupx/uk-small-restaurant-multi-channel-data)
(downloaded 2 May 2026).

To run the notebook:

1. Download the dataset from Kaggle and place the raw CSVs in `data/raw/`.
2. Build the cleaned sales table (cancelled orders removed, `YearMonth` and
   `CM_pct = Est. Profit / Gross Sales` added) and save it as `data/ActiveSales.csv`.
   This is the `ActiveSales` tab of the analysis workbook.
