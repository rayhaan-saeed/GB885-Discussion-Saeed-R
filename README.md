# S&P 500 Macroeconomic Correlation Study

## What this is
A study of how the S&P 500 index has fluctuated over the last 10 years, 
and whether that performance correlates with key macroeconomic indicators.

## Business question it answers
Is S&P 500 performance correlated with the Fed Funds rate, the unemployment 
rate, and inflation (as measured by the CPI Index)?

## Data sources
- S&P 500 index values
- Fed Funds rate
- Unemployment rate
- CPI Index

## How to run it
1. Open `GB885_Assignment_6_Saeed_R.ipynb` in Google Colab.
2. Run all cells from top to bottom (Runtime → Run all).
3. Requires `pandas`, `numpy` (imported in the first cell).

## What I found
CPI (CPIAUCSL) showed by far the strongest relationship with the S&P 500, 
with a correlation of 0.94 — a near-perfect positive correlation. This is 
worth interpreting cautiously, though: both series have simply trended 
upward over the last decade, so this may reflect two coincident upward 
trends rather than CPI actually driving market performance. The Fed Funds 
rate showed a moderate positive correlation (0.60), while the unemployment 
rate showed almost no linear relationship with the S&P 500 (-0.14) in 
this dataset.
