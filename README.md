# Decomposing Economic Time Series

## Objective

I examined seasonal patterns in U.S. retail sales and tested for
stationarity and structural breaks in U.S. real GDP.

## Methodology

- I downloaded 322 months of unadjusted U.S. retail sales (RSXFSN)
  and quarterly real GDP (GDPC1) from 1990 using FRED.
- I applied classical multiplicative decomposition to retail sales
  and ran robust STL on log retail sales.
- I used ADF and KPSS tests on real GDP in levels and after
  first-differencing.
- I applied PELT with the RBF cost model and a penalty of 1 to
  quarterly GDP growth.
- I wrote a pandas function to rebuild the twelve classical seasonal
  factors and checked its results against the library output.

## Key Findings

- December had the highest retail sales seasonal factor at 1.1465.
  February had the lowest at 0.8885.
- The residual standard deviation was 0.0236 for STL on the log
  scale and 0.0204 for classical decomposition.
- The ADF and KPSS results indicated that real GDP was nonstationary
  in levels and stationary after first-differencing.
- PELT detected four breakpoints: 1991-04-01, 2000-01-01,
  2020-01-01, and 2021-04-01.
- The December seasonal factor was 1.1637 in 2000–2009 and 1.1274
  in 2015–2024. The December seasonal increase was smaller in the
  later period.
