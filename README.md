# Decomposing Economic Time Series

## Objective

I examined seasonal patterns in U.S. retail sales, tested real GDP for stationarity, and looked for structural breaks in economic growth rates.

## Methodology

- I used `fredapi` to pull 322 monthly observations of U.S. retail sales without seasonal adjustment (RSXFSN) and quarterly real GDP (GDPC1) from 1990 onward.
- I applied classical multiplicative decomposition to retail sales and ran robust STL on log retail sales to downweight outliers.
- I used the ADF and KPSS tests on real GDP in levels and after first-differencing.
- I used PELT in `ruptures` with the RBF cost model and a penalty of 1 to detect breaks in quarterly GDP growth.
- I wrote and checked `seasonal_index()`, a pandas function that rebuilds the classical seasonal factors.
- For the bonus, I ran robust STL on the log Boston Case–Shiller Home Price Index and applied PELT to its monthly growth rate.

## Key Findings

- December had the highest retail sales seasonal factor at 1.1465. February had the lowest at 0.8885.
- The residual standard deviation was 0.0236 for STL on the log scale and 0.0204 for classical decomposition.
- The ADF and KPSS results indicated that real GDP was nonstationary in levels and stationary after first-differencing.
- PELT detected four breaks in quarterly GDP growth: 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01.
- The December seasonal factor was 1.1637 in 2000–2009 and 1.1274 in 2015–2024. The December seasonal increase was smaller in the later period.
- The Boston home price trend rose faster after 2020. PELT detected seven breaks in monthly home price growth, including one in January 2020.
