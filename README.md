# Foreign Direct Investment, 1991 to 2019: descriptive analysis

Notebook: `FDI_Descriptive_Analysis.ipynb`. Data: yearly FDI inflows per country in millions USD plus a region label.

## Steps

1. Missing values: columns with more than half missing are dropped, the rest imputed.
2. The wide year columns are reshaped to long format; monthly values are aggregated to years.
3. Top-5 recipient countries over time, regional totals and shares (line plots and pie charts), peak years per region.

## Takeaway

Total FDI in the sample declines over the period, with Russia showing one of the steepest drops; the regional split shifts towards Asia.

Stack: pandas, NumPy, matplotlib, seaborn.
