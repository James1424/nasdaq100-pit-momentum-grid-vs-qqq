# Nasdaq-100 Point-in-Time Momentum Grid Backtest vs QQQ

This project compares Nasdaq-100 average-momentum strategies using five momentum windows:

- 3-month average momentum
- 4-month average momentum
- 5-month average momentum
- 6-month average momentum
- 7-month average momentum

For each momentum window, the project tests:

- Top 1 / Top 2 / Top 3 selected stocks
- 1 / 2 / 3 month holding periods
- Monthly decisions from 2016 to the latest available completed holding period

The README is automatically regenerated from the CSV outputs. For each momentum window, the README shows:

1. Backtest Yearly Compounded Returns
2. Benchmark Comparison Summary vs QQQ
3. Summary
4. Latest Top-3 Monthly Selections

The full monthly decision-level data is saved in `output/momentum_grid_detail.csv`.

Last updated: **2026-12-06 16:54 UTC**

## Method

- Stock universe: monthly point-in-time Nasdaq-100 constituents
- Decision date: first available trading day of each month
- Momentum definition: average of the previous N one-month returns based on month-start adjusted close prices
- Momentum windows: 3 / 4 / 5 / 6 / 7 months
- Buy price: adjusted close on the decision date
- Sell price: adjusted close on the first trading day after the selected holding period
- Portfolio return: equal-weighted average return of the selected stocks
- Yearly compounded return: non-overlapping compounding path starting from January

## Universe Rule

At every decision date, the project reconstructs the Nasdaq-100 list that was effective at that date and recomputes the momentum ranking only inside that universe.

If a component change happens after a monthly decision date, that change is not used until the next monthly decision. For example, if the index changes on May 18, the May 1 decision still uses the May 1 universe, while the June 1 decision uses the updated universe.

Data source for constituents and component changes: `https://en.wikipedia.org/wiki/Nasdaq-100`.

**Interpretation note.** This point-in-time version can differ from a static-current-universe backtest. If a stock was added to the Nasdaq-100 after a decision date, it is excluded from that month even if it has strong momentum. This avoids look-ahead bias, but it also means results will not exactly match older projects that used today's Nasdaq-100 list for all historical months.

- Current Nasdaq-100 tickers saved: **101**
- Component-change rows saved: **225**

## QQQ Benchmark Yearly Compounded Returns

|   Year | QQQ Hold 1M   | QQQ Hold 2M   | QQQ Hold 3M   |
|-------:|:--------------|:--------------|:--------------|
|   2016 | 10.38%        | 10.38%        | 10.38%        |
|   2017 | 33.79%        | 33.79%        | 33.79%        |
|   2018 | -1.45%        | -1.45%        | -1.45%        |
|   2019 | 40.72%        | 40.72%        | 40.72%        |
|   2020 | 43.91%        | 43.91%        | 43.91%        |
|   2021 | 30.49%        | 30.49%        | 30.49%        |
|   2022 | -33.67%       | -33.67%       | -33.67%       |
|   2023 | 53.27%        | 53.27%        | 53.27%        |
|   2024 | 27.49%        | 27.49%        | 27.49%        |
|   2025 | 20.77%        | 20.77%        | 20.77%        |
|   2026 | 9.65%         | 11.46%        | 21.44%        |

## 3-Month Momentum Strategy

### Backtest Yearly Compounded Returns

The table below uses non-overlapping compounding paths starting from January.
Hold 1M compounds monthly decisions Jan through Dec, Hold 2M compounds Jan/Mar/May/Jul/Sep/Nov decisions, and Hold 3M compounds Jan/Apr/Jul/Oct decisions.
The current year is labelled YTD when it is incomplete.

| Year       | Top 1 Hold 1M   | Top 1 Hold 2M   | Top 1 Hold 3M   | Top 2 Hold 1M   | Top 2 Hold 2M   | Top 2 Hold 3M   | Top 3 Hold 1M   | Top 3 Hold 2M   | Top 3 Hold 3M   |
|:-----------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|
| 2016       | 19.17%          | 9.03%           | 42.42%          | 8.39%           | 4.09%           | 31.03%          | 7.78%           | -1.42%          | 49.32%          |
| 2017       | 10.20%          | 3.61%           | 59.12%          | 36.48%          | 13.47%          | 59.86%          | 32.79%          | 17.21%          | 37.77%          |
| 2018       | -15.71%         | -9.29%          | 4.13%           | -29.62%         | -22.03%         | -16.62%         | -2.80%          | -13.68%         | -0.91%          |
| 2019       | -7.04%          | 12.87%          | 57.13%          | 38.42%          | 41.42%          | 55.36%          | 60.65%          | 53.62%          | 48.54%          |
| 2020       | 187.78%         | 333.27%         | 748.06%         | 217.76%         | 189.74%         | 232.58%         | 233.64%         | 182.97%         | 132.24%         |
| 2021       | 37.41%          | 14.60%          | -15.75%         | 46.42%          | 44.67%          | -1.15%          | 54.55%          | 43.42%          | -2.04%          |
| 2022       | -64.55%         | -54.27%         | -40.71%         | -50.85%         | -36.70%         | -37.57%         | -38.66%         | -40.48%         | -28.47%         |
| 2023       | 29.40%          | -13.11%         | 75.90%          | 73.75%          | 76.43%          | 65.11%          | 36.04%          | 61.66%          | 46.04%          |
| 2024       | -38.20%         | -18.26%         | -3.07%          | -3.39%          | -5.60%          | 19.36%          | 8.56%           | 13.07%          | 24.35%          |
| 2025       | 22.84%          | 274.61%         | -20.89%         | 8.24%           | 149.46%         | 13.92%          | 6.65%           | 66.36%          | 35.75%          |
| 2026 (YTD) | -31.30%         | 66.22%          | 94.02%          | 2.51%           | 82.61%          | 107.90%         | 28.60%          | 93.30%          | 140.72%         |

### Benchmark Comparison Summary vs QQQ

This table compares each strategy combination with QQQ using the same non-overlapping holding-period path.

|   Top N |   Holding Months | Avg Strategy Yearly Return   | Avg QQQ Yearly Return   | Avg Excess Return   | Beat Rate vs QQQ   | Best Excess   | Worst Excess   |
|--------:|-----------------:|:-----------------------------|:------------------------|:--------------------|:-------------------|:--------------|:---------------|
|       1 |                1 | 13.64%                       | 21.40%                  | -7.76%              | 36.36%             | 143.87%       | -65.69%        |
|       1 |                2 | 56.30%                       | 21.56%                  | 34.74%              | 27.27%             | 289.36%       | -66.38%        |
|       1 |                3 | 90.94%                       | 22.47%                  | 68.47%              | 63.64%             | 704.15%       | -46.24%        |
|       2 |                1 | 31.65%                       | 21.40%                  | 10.25%              | 36.36%             | 173.85%       | -30.88%        |
|       2 |                2 | 48.87%                       | 21.56%                  | 27.31%              | 54.55%             | 145.83%       | -33.09%        |
|       2 |                3 | 48.16%                       | 22.47%                  | 25.69%              | 54.55%             | 188.67%       | -31.64%        |
|       3 |                1 | 38.89%                       | 21.40%                  | 17.49%              | 36.36%             | 189.74%       | -18.93%        |
|       3 |                2 | 43.28%                       | 21.56%                  | 21.72%              | 54.55%             | 139.06%       | -16.58%        |
|       3 |                3 | 43.94%                       | 22.47%                  | 21.47%              | 72.73%             | 119.29%       | -32.53%        |

### Summary

|   Momentum Window |   Top N |   Holding Months |   Trades | Avg Return   | Median Return   | Win Rate   | Best Return   | Worst Return   |
|------------------:|--------:|-----------------:|---------:|:-------------|:----------------|:-----------|:--------------|:---------------|
|                 3 |       1 |                1 |      131 | 1.17%        | -0.95%          | 47.33%     | 81.29%        | -35.24%        |
|                 3 |       1 |                2 |      130 | 6.43%        | 0.90%           | 52.31%     | 112.15%       | -46.80%        |
|                 3 |       1 |                3 |      129 | 12.54%       | 2.03%           | 51.16%     | 151.03%       | -50.66%        |
|                 3 |       2 |                1 |      131 | 2.16%        | -0.07%          | 49.62%     | 58.37%        | -24.59%        |
|                 3 |       2 |                2 |      130 | 6.32%        | 1.89%           | 55.38%     | 100.59%       | -34.20%        |
|                 3 |       2 |                3 |      129 | 9.92%        | 4.43%           | 64.34%     | 126.68%       | -28.37%        |
|                 3 |       3 |                1 |      131 | 2.70%        | 0.60%           | 52.67%     | 50.97%        | -27.25%        |
|                 3 |       3 |                2 |      130 | 6.34%        | 3.36%           | 61.54%     | 121.61%       | -31.41%        |
|                 3 |       3 |                3 |      129 | 9.26%        | 4.33%           | 68.99%     | 111.70%       | -29.19%        |

### Latest Top-3 Monthly Selections

This table shows the latest Top-3 monthly selections, their momentum values, and the realized 1M / 2M / 3M holding returns for each selected stock.

| Decision Month   | Decision Date   | Top 1   | Top 1 Momentum   | Top 1 1M Return   | Top 1 2M Return   | Top 1 3M Return   | Top 2   | Top 2 Momentum   | Top 2 1M Return   | Top 2 2M Return   | Top 2 3M Return   | Top 3   | Top 3 Momentum   | Top 3 1M Return   | Top 3 2M Return   | Top 3 3M Return   | Avg Momentum   |
|:-----------------|:----------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:---------------|
| 2025-12          | 2025-12-01      | MU      | 28.37%           | 31.23%            | 82.14%            | 71.69%            | INTC    | 19.88%           | -1.57%            | 21.99%            | 13.72%            | LRCX    | 18.79%           | 19.75%            | 53.69%            | 49.48%            | 22.35%         |
| 2026-01          | 2026-01-02      | MU      | 20.87%           | 38.80%            | 30.83%            | 16.67%            | AMD     | 14.88%           | 10.20%            | -11.12%           | -5.93%            | WDC     | 13.12%           | 43.97%            | 43.89%            | 58.70%            | 16.29%         |
| 2026-02          | 2026-02-02      | MU      | 24.16%           | -5.74%            | -15.94%           | 23.90%            | WDC     | 20.78%           | -0.06%            | 10.23%            | 59.76%            | STX     | 19.67%           | -12.34%           | -2.10%            | 68.19%            | 21.54%         |
| 2026-03          | 2026-03-02      | MU      | 21.43%           | -10.82%           | 31.45%            | 151.03%           | WDC     | 19.59%           | 10.29%            | 59.85%            | 102.33%           | LRCX    | 15.12%           | -3.78%            | 11.27%            | 37.45%            | 18.71%         |
| 2026-04          | 2026-04-01      | WDC     | 18.07%           | 44.94%            | 83.45%            | 101.03%           | STX     | 16.64%           | 71.80%            | 117.73%           | 116.45%           | ARM     | 11.40%           | 36.18%            | 163.66%           | 117.62%           | 15.37%         |
| 2026-05          | 2026-05-01      | INTC    | 35.40%           | 9.75%             | 27.50%            | -8.65%            | MRVL    | 29.81%           | 33.03%            | 64.93%            | 17.51%            | ARM     | 25.73%           | 93.60%            | 59.80%            | 13.20%            | 30.31%         |
| 2026-06          | 2026-06-01      | ARM     | 51.49%           | -17.46%           | -41.53%           | -42.57%           | SNDK    | 43.88%           | 15.37%            | -26.88%           | -12.75%           | MU      | 42.52%           | -0.31%            | -19.88%           | -9.84%            | 45.96%         |
| 2026-07          | 2026-07-01      | ALAB    | 61.05%           | -25.49%           | -35.03%           | -17.28%           | MU      | 46.02%           | -19.63%           | -9.56%            | 6.32%             | SNDK    | 45.04%           | -36.62%           | -24.37%           | -12.03%           | 50.70%         |
| 2026-08          | 2026-08-03      | DDOG    | 32.07%           | -18.19%           | 1.05%             | -21.02%           | PANW    | 27.23%           | 4.31%             | 14.15%            | 1.32%             | FTNT    | 27.08%           | -0.83%            | 9.50%             | -22.67%           | 28.79%         |
| 2026-09          | 2026-09-01      | REGN    | 11.39%           | -10.80%           | 16.68%            | 18.82%            | DASH    | 11.11%           | -19.27%           | -15.77%           | -25.04%           | AMGN    | 10.32%           | -7.04%            | 6.24%             | 7.12%             | 10.94%         |
| 2026-10          | 2026-10-01      | MSTR    | 20.58%           | -18.53%           | -46.80%           |                   | PLTR    | 16.25%           | -6.16%            | -4.99%            |                   | WDAY    | 13.68%           | 6.09%             | -7.26%            |                   | 16.84%         |
| 2026-11          | 2026-11-02      | PLTR    | 14.22%           | 1.24%             |                   |                   | MSTR    | 13.88%           | -34.70%           |                   |                   | SHOP    | 10.30%           | -9.82%            |                   |                   | 12.80%         |

_Note: The ranking is still recomputed using the Nasdaq-100 universe effective at each decision date. Universe audit fields are kept in `output/momentum_grid_detail.csv`, but are intentionally omitted here to keep the README readable._

## 4-Month Momentum Strategy

### Backtest Yearly Compounded Returns

The table below uses non-overlapping compounding paths starting from January.
Hold 1M compounds monthly decisions Jan through Dec, Hold 2M compounds Jan/Mar/May/Jul/Sep/Nov decisions, and Hold 3M compounds Jan/Apr/Jul/Oct decisions.
The current year is labelled YTD when it is incomplete.

| Year       | Top 1 Hold 1M   | Top 1 Hold 2M   | Top 1 Hold 3M   | Top 2 Hold 1M   | Top 2 Hold 2M   | Top 2 Hold 3M   | Top 3 Hold 1M   | Top 3 Hold 2M   | Top 3 Hold 3M   |
|:-----------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|
| 2016       | 45.00%          | 41.34%          | 42.42%          | 70.46%          | 55.25%          | 52.85%          | 68.55%          | 46.13%          | 50.00%          |
| 2017       | 34.87%          | 65.10%          | 45.41%          | 24.04%          | 38.57%          | 37.98%          | 26.54%          | 34.21%          | 50.33%          |
| 2018       | 46.00%          | 5.41%           | 78.54%          | 12.07%          | -11.46%         | 28.90%          | 13.54%          | -5.47%          | 23.00%          |
| 2019       | 54.76%          | 40.46%          | 10.51%          | 21.04%          | 13.49%          | 30.70%          | 30.76%          | 9.55%           | 48.73%          |
| 2020       | 378.18%         | 728.89%         | 689.80%         | 246.57%         | 355.80%         | 194.48%         | 139.70%         | 254.32%         | 157.77%         |
| 2021       | 56.10%          | 199.57%         | 8.76%           | 8.14%           | 73.52%          | -4.93%          | 6.17%           | 39.25%          | -2.37%          |
| 2022       | -46.95%         | -44.08%         | -15.56%         | -38.60%         | -33.81%         | -11.29%         | -30.72%         | -12.63%         | 14.82%          |
| 2023       | 93.83%          | 70.81%          | 108.04%         | 83.60%          | 71.78%          | 81.04%          | 63.67%          | 89.92%          | 46.51%          |
| 2024       | 87.56%          | 109.68%         | 146.41%         | 22.90%          | -0.39%          | 30.64%          | 33.67%          | 5.98%           | 20.41%          |
| 2025       | 200.33%         | 44.96%          | 119.26%         | 74.00%          | 79.08%          | 89.13%          | 68.33%          | 105.02%         | 54.08%          |
| 2026 (YTD) | 36.26%          | 85.80%          | 94.02%          | 58.53%          | 95.82%          | 145.28%         | 41.85%          | 80.06%          | 175.32%         |

### Benchmark Comparison Summary vs QQQ

This table compares each strategy combination with QQQ using the same non-overlapping holding-period path.

|   Top N |   Holding Months | Avg Strategy Yearly Return   | Avg QQQ Yearly Return   | Avg Excess Return   | Beat Rate vs QQQ   | Best Excess   | Worst Excess   |
|--------:|-----------------:|:-----------------------------|:------------------------|:--------------------|:-------------------|:--------------|:---------------|
|       1 |                1 | 89.63%                       | 21.40%                  | 68.23%              | 90.91%             | 334.27%       | -13.27%        |
|       1 |                2 | 122.54%                      | 21.56%                  | 100.98%             | 81.82%             | 684.98%       | -10.41%        |
|       1 |                3 | 120.69%                      | 22.47%                  | 98.23%              | 81.82%             | 645.89%       | -30.20%        |
|       2 |                1 | 52.98%                       | 21.40%                  | 31.58%              | 54.55%             | 202.67%       | -22.35%        |
|       2 |                2 | 67.06%                       | 21.56%                  | 45.50%              | 63.64%             | 311.89%       | -27.88%        |
|       2 |                3 | 61.34%                       | 22.47%                  | 38.88%              | 81.82%             | 150.57%       | -35.42%        |
|       3 |                1 | 42.00%                       | 21.40%                  | 20.61%              | 72.73%             | 95.79%        | -24.32%        |
|       3 |                2 | 58.76%                       | 21.56%                  | 37.20%              | 72.73%             | 210.41%       | -31.17%        |
|       3 |                3 | 58.05%                       | 22.47%                  | 35.59%              | 72.73%             | 153.89%       | -32.86%        |

### Summary

|   Momentum Window |   Top N |   Holding Months |   Trades | Avg Return   | Median Return   | Win Rate   | Best Return   | Worst Return   |
|------------------:|--------:|-----------------:|---------:|:-------------|:----------------|:-----------|:--------------|:---------------|
|                 4 |       1 |                1 |      131 | 5.95%        | 1.83%           | 56.49%     | 81.29%        | -35.24%        |
|                 4 |       1 |                2 |      130 | 12.85%       | 9.49%           | 63.85%     | 132.93%       | -41.53%        |
|                 4 |       1 |                3 |      129 | 18.36%       | 13.89%          | 68.22%     | 151.03%       | -42.57%        |
|                 4 |       2 |                1 |      131 | 3.65%        | 1.90%           | 58.02%     | 58.37%        | -31.05%        |
|                 4 |       2 |                2 |      130 | 8.33%        | 6.34%           | 64.62%     | 100.59%       | -34.20%        |
|                 4 |       2 |                3 |      129 | 12.04%       | 6.31%           | 72.87%     | 126.68%       | -27.66%        |
|                 4 |       3 |                1 |      131 | 3.24%        | 1.41%           | 56.49%     | 54.71%        | -30.29%        |
|                 4 |       3 |                2 |      130 | 7.60%        | 4.85%           | 64.62%     | 127.56%       | -27.35%        |
|                 4 |       3 |                3 |      129 | 11.25%       | 6.89%           | 71.32%     | 132.70%       | -33.11%        |

### Latest Top-3 Monthly Selections

This table shows the latest Top-3 monthly selections, their momentum values, and the realized 1M / 2M / 3M holding returns for each selected stock.

| Decision Month   | Decision Date   | Top 1   | Top 1 Momentum   | Top 1 1M Return   | Top 1 2M Return   | Top 1 3M Return   | Top 2   | Top 2 Momentum   | Top 2 1M Return   | Top 2 2M Return   | Top 2 3M Return   | Top 3   | Top 3 Momentum   | Top 3 1M Return   | Top 3 2M Return   | Top 3 3M Return   | Avg Momentum   |
|:-----------------|:----------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:---------------|
| 2025-12          | 2025-12-01      | MU      | 24.52%           | 31.23%            | 82.14%            | 71.69%            | INTC    | 21.26%           | -1.57%            | 21.99%            | 13.72%            | APP     | 15.41%           | -0.85%            | -22.55%           | -30.57%           | 20.40%         |
| 2026-01          | 2026-01-02      | MU      | 29.09%           | 38.80%            | 30.83%            | 16.67%            | WDC     | 24.74%           | 43.97%            | 43.89%            | 58.70%            | LRCX    | 19.03%           | 28.34%            | 24.82%            | 20.11%            | 24.29%         |
| 2026-02          | 2026-02-02      | MU      | 25.35%           | -5.74%            | -15.94%           | 23.90%            | WDC     | 20.83%           | -0.06%            | 10.23%            | 59.76%            | STX     | 15.60%           | -12.34%           | -2.10%            | 68.19%            | 20.60%         |
| 2026-03          | 2026-03-02      | MU      | 16.68%           | -10.82%           | 31.45%            | 151.03%           | WDC     | 15.57%           | 10.29%            | 59.85%            | 102.33%           | AMAT    | 12.13%           | -4.94%            | 4.54%             | 23.26%            | 14.80%         |
| 2026-04          | 2026-04-01      | WDC     | 17.27%           | 44.94%            | 83.45%            | 101.03%           | STX     | 14.16%           | 71.80%            | 117.73%           | 116.45%           | MU      | 13.37%           | 47.40%            | 181.50%           | 180.63%           | 14.93%         |
| 2026-05          | 2026-05-01      | SNDK    | 54.50%           | 48.39%            | 71.21%            | 8.51%             | INTC    | 32.53%           | 9.75%             | 27.50%            | -8.65%            | STX     | 30.43%           | 26.73%            | 25.99%            | 14.41%            | 39.15%         |
| 2026-06          | 2026-06-01      | ARM     | 42.70%           | -17.46%           | -41.53%           | -42.57%           | SNDK    | 31.18%           | 15.37%            | -26.88%           | -12.75%           | MRVL    | 30.61%           | 23.98%            | -11.67%           | -4.10%            | 34.83%         |
| 2026-07          | 2026-07-01      | ALAB    | 42.84%           | -25.49%           | -35.03%           | -17.28%           | SNDK    | 36.75%           | -36.62%           | -24.37%           | -12.03%           | MRVL    | 35.91%           | -28.75%           | -22.65%           | -1.43%            | 38.50%         |
| 2026-08          | 2026-08-03      | ALAB    | 39.42%           | -12.81%           | 11.02%            | -28.46%           | MU      | 29.61%           | 12.53%            | 32.30%            | 0.51%             | DDOG    | 28.66%           | -18.19%           | 1.05%             | -21.02%           | 32.56%         |
| 2026-09          | 2026-09-01      | PANW    | 21.50%           | 9.43%             | -2.86%            | 9.80%             | MU      | 20.89%           | 17.56%            | -10.68%           | -21.61%           | CRWD    | 20.37%           | 23.72%            | 12.43%            | 8.32%             | 20.92%         |
| 2026-10          | 2026-10-01      | CRWD    | 8.39%            | -9.12%            | -12.45%           |                   | MRVL    | 7.80%            | -36.05%           | -42.67%           |                   | PANW    | 7.38%            | -11.24%           | 0.33%             |                   | 7.86%          |
| 2026-11          | 2026-11-02      | REGN    | 12.54%           | 1.83%             |                   |                   | WDAY    | 11.78%           | -12.58%           |                   |                   | MSTR    | 10.80%           | -34.70%           |                   |                   | 11.71%         |

_Note: The ranking is still recomputed using the Nasdaq-100 universe effective at each decision date. Universe audit fields are kept in `output/momentum_grid_detail.csv`, but are intentionally omitted here to keep the README readable._

## 5-Month Momentum Strategy

### Backtest Yearly Compounded Returns

The table below uses non-overlapping compounding paths starting from January.
Hold 1M compounds monthly decisions Jan through Dec, Hold 2M compounds Jan/Mar/May/Jul/Sep/Nov decisions, and Hold 3M compounds Jan/Apr/Jul/Oct decisions.
The current year is labelled YTD when it is incomplete.

| Year       | Top 1 Hold 1M   | Top 1 Hold 2M   | Top 1 Hold 3M   | Top 2 Hold 1M   | Top 2 Hold 2M   | Top 2 Hold 3M   | Top 3 Hold 1M   | Top 3 Hold 2M   | Top 3 Hold 3M   |
|:-----------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|
| 2016       | 52.68%          | 78.01%          | 61.02%          | 58.42%          | 99.51%          | 87.71%          | 54.46%          | 67.11%          | 67.26%          |
| 2017       | 47.53%          | 69.64%          | 43.20%          | 35.86%          | 36.02%          | 59.84%          | 46.34%          | 35.38%          | 52.19%          |
| 2018       | -40.91%         | -27.39%         | -42.84%         | -9.65%          | -14.18%         | -34.82%         | -17.51%         | -18.14%         | -25.41%         |
| 2019       | 61.25%          | 71.77%          | 64.03%          | 25.31%          | 36.58%          | 62.92%          | 23.15%          | 20.82%          | 44.93%          |
| 2020       | 127.76%         | 606.06%         | 261.50%         | 207.22%         | 374.52%         | 228.67%         | 159.39%         | 191.53%         | 127.00%         |
| 2021       | 142.64%         | 62.82%          | 60.80%          | 66.70%          | 6.84%           | 12.85%          | 44.13%          | 12.79%          | 10.37%          |
| 2022       | -36.29%         | -40.09%         | -19.46%         | -25.15%         | -24.72%         | 12.10%          | -27.36%         | -31.72%         | 5.97%           |
| 2023       | 222.98%         | 127.88%         | 65.65%          | 117.94%         | 65.27%          | 64.08%          | 56.10%          | 33.70%          | 44.24%          |
| 2024       | -15.61%         | -34.72%         | -11.78%         | 25.68%          | -1.39%          | -4.75%          | 23.86%          | 13.88%          | 19.89%          |
| 2025       | 57.11%          | 96.03%          | 22.44%          | 91.62%          | 118.47%         | 109.77%         | 105.17%         | 100.24%         | 87.66%          |
| 2026 (YTD) | 110.69%         | 68.10%          | 103.18%         | 78.24%          | 72.24%          | 143.36%         | 63.55%          | 38.06%          | 175.24%         |

### Benchmark Comparison Summary vs QQQ

This table compares each strategy combination with QQQ using the same non-overlapping holding-period path.

|   Top N |   Holding Months | Avg Strategy Yearly Return   | Avg QQQ Yearly Return   | Avg Excess Return   | Beat Rate vs QQQ   | Best Excess   | Worst Excess   |
|--------:|-----------------:|:-----------------------------|:------------------------|:--------------------|:-------------------|:--------------|:---------------|
|       1 |                1 | 66.35%                       | 21.40%                  | 44.95%              | 72.73%             | 169.71%       | -43.10%        |
|       1 |                2 | 98.01%                       | 21.56%                  | 76.45%              | 72.73%             | 562.16%       | -62.21%        |
|       1 |                3 | 55.25%                       | 22.47%                  | 32.78%              | 81.82%             | 217.59%       | -41.39%        |
|       2 |                1 | 61.11%                       | 21.40%                  | 39.71%              | 72.73%             | 163.32%       | -15.41%        |
|       2 |                2 | 69.92%                       | 21.56%                  | 48.36%              | 63.64%             | 330.61%       | -28.88%        |
|       2 |                3 | 67.43%                       | 22.47%                  | 44.96%              | 72.73%             | 184.76%       | -33.37%        |
|       3 |                1 | 48.30%                       | 21.40%                  | 26.90%              | 72.73%             | 115.49%       | -17.57%        |
|       3 |                2 | 42.15%                       | 21.56%                  | 20.59%              | 54.55%             | 147.62%       | -19.90%        |
|       3 |                3 | 55.39%                       | 22.47%                  | 32.93%              | 63.64%             | 153.80%       | -23.96%        |

### Summary

|   Momentum Window |   Top N |   Holding Months |   Trades | Avg Return   | Median Return   | Win Rate   | Best Return   | Worst Return   |
|------------------:|--------:|-----------------:|---------:|:-------------|:----------------|:-----------|:--------------|:---------------|
|                 5 |       1 |                1 |      131 | 4.77%        | 2.45%           | 56.49%     | 81.29%        | -41.01%        |
|                 5 |       1 |                2 |      130 | 11.28%       | 7.31%           | 62.31%     | 132.93%       | -40.06%        |
|                 5 |       1 |                3 |      129 | 16.37%       | 8.78%           | 62.79%     | 151.03%       | -48.38%        |
|                 5 |       2 |                1 |      131 | 4.30%        | 2.14%           | 61.83%     | 58.37%        | -27.84%        |
|                 5 |       2 |                2 |      130 | 8.68%        | 5.22%           | 70.77%     | 100.59%       | -34.20%        |
|                 5 |       2 |                3 |      129 | 13.66%       | 9.11%           | 70.54%     | 144.33%       | -35.86%        |
|                 5 |       3 |                1 |      131 | 3.52%        | 1.42%           | 62.60%     | 54.71%        | -27.80%        |
|                 5 |       3 |                2 |      130 | 7.06%        | 4.13%           | 68.46%     | 127.56%       | -29.65%        |
|                 5 |       3 |                3 |      129 | 11.34%       | 7.45%           | 72.87%     | 132.70%       | -33.11%        |

### Latest Top-3 Monthly Selections

This table shows the latest Top-3 monthly selections, their momentum values, and the realized 1M / 2M / 3M holding returns for each selected stock.

| Decision Month   | Decision Date   | Top 1   | Top 1 Momentum   | Top 1 1M Return   | Top 1 2M Return   | Top 1 3M Return   | Top 2   | Top 2 Momentum   | Top 2 1M Return   | Top 2 2M Return   | Top 2 3M Return   | Top 3   | Top 3 Momentum   | Top 3 1M Return   | Top 3 2M Return   | Top 3 3M Return   | Avg Momentum   |
|:-----------------|:----------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:---------------|
| 2025-12          | 2025-12-01      | MU      | 16.99%           | 31.23%            | 82.14%            | 71.69%            | APP     | 14.85%           | -0.85%            | -22.55%           | -30.57%           | INTC    | 13.91%           | -1.57%            | 21.99%            | 13.72%            | 15.25%         |
| 2026-01          | 2026-01-02      | MU      | 25.86%           | 38.80%            | 30.83%            | 16.67%            | WDC     | 21.20%           | 43.97%            | 43.89%            | 58.70%            | INTC    | 16.69%           | 23.95%            | 15.54%            | 21.97%            | 21.25%         |
| 2026-02          | 2026-02-02      | MU      | 31.03%           | -5.74%            | -15.94%           | 23.90%            | WDC     | 28.59%           | -0.06%            | 10.23%            | 59.76%            | STX     | 22.71%           | -12.34%           | -2.10%            | 68.19%            | 27.44%         |
| 2026-03          | 2026-03-02      | MU      | 19.13%           | -10.82%           | 31.45%            | 151.03%           | WDC     | 16.66%           | 10.29%            | 59.85%            | 102.33%           | AMAT    | 11.54%           | -4.94%            | 4.54%             | 23.26%            | 15.78%         |
| 2026-04          | 2026-04-01      | WDC     | 14.51%           | 44.94%            | 83.45%            | 101.03%           | STX     | 11.67%           | 71.80%            | 117.73%           | 116.45%           | MU      | 11.18%           | 47.40%            | 181.50%           | 180.63%           | 12.46%         |
| 2026-05          | 2026-05-01      | SNDK    | 49.79%           | 48.39%            | 71.21%            | 8.51%             | INTC    | 25.71%           | 9.75%             | 27.50%            | -8.65%            | STX     | 25.69%           | 26.73%            | 25.99%            | 14.41%            | 33.73%         |
| 2026-06          | 2026-06-01      | SNDK    | 53.28%           | 15.37%            | -26.88%           | -12.75%           | ARM     | 32.80%           | -17.46%           | -41.53%           | -42.57%           | MU      | 32.12%           | -0.31%            | -19.88%           | -9.84%            | 39.40%         |
| 2026-07          | 2026-07-01      | ARM     | 30.66%           | -29.16%           | -30.42%           | -13.37%           | ALAB    | 30.09%           | -25.49%           | -35.03%           | -17.28%           | MRVL    | 29.29%           | -28.75%           | -22.65%           | -1.43%            | 30.01%         |
| 2026-08          | 2026-08-03      | ALAB    | 29.17%           | -12.81%           | 11.02%            | -28.46%           | DDOG    | 24.29%           | -18.19%           | 1.05%             | -21.02%           | MRVL    | 22.98%           | 8.57%             | 38.34%            | -11.52%           | 25.48%         |
| 2026-09          | 2026-09-01      | ALAB    | 28.97%           | 27.33%            | -17.95%           | -19.14%           | MU      | 26.19%           | 17.56%            | -10.68%           | -21.61%           | SNDK    | 23.56%           | 16.32%            | -30.05%           | -51.14%           | 26.24%         |
| 2026-10          | 2026-10-01      | CRWD    | 21.04%           | -9.12%            | -12.45%           |                   | DDOG    | 20.31%           | -21.83%           | -33.13%           |                   | MU      | 20.23%           | -24.03%           | -33.32%           |                   | 20.53%         |
| 2026-11          | 2026-11-02      | REGN    | 10.84%           | 1.83%             |                   |                   | ROP     | 7.96%            | 0.68%             |                   |                   | AMGN    | 7.64%            | 0.83%             |                   |                   | 8.81%          |

_Note: The ranking is still recomputed using the Nasdaq-100 universe effective at each decision date. Universe audit fields are kept in `output/momentum_grid_detail.csv`, but are intentionally omitted here to keep the README readable._

## 6-Month Momentum Strategy

### Backtest Yearly Compounded Returns

The table below uses non-overlapping compounding paths starting from January.
Hold 1M compounds monthly decisions Jan through Dec, Hold 2M compounds Jan/Mar/May/Jul/Sep/Nov decisions, and Hold 3M compounds Jan/Apr/Jul/Oct decisions.
The current year is labelled YTD when it is incomplete.

| Year       | Top 1 Hold 1M   | Top 1 Hold 2M   | Top 1 Hold 3M   | Top 2 Hold 1M   | Top 2 Hold 2M   | Top 2 Hold 3M   | Top 3 Hold 1M   | Top 3 Hold 2M   | Top 3 Hold 3M   |
|:-----------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|
| 2016       | 130.52%         | 149.63%         | 129.23%         | 93.32%          | 64.74%          | 38.95%          | 74.52%          | 73.33%          | 61.40%          |
| 2017       | 20.61%          | 20.08%          | 43.20%          | 23.10%          | 40.19%          | 64.12%          | 32.87%          | 46.14%          | 58.09%          |
| 2018       | -37.74%         | -52.06%         | -57.63%         | -17.62%         | -26.32%         | -27.41%         | -19.95%         | -20.89%         | -13.03%         |
| 2019       | 91.14%          | 108.69%         | 76.13%          | 44.60%          | 49.39%          | 40.96%          | 55.60%          | 52.67%          | 39.99%          |
| 2020       | 130.69%         | 261.50%         | 689.80%         | 259.41%         | 350.75%         | 309.03%         | 227.63%         | 282.42%         | 228.81%         |
| 2021       | 45.93%          | 47.01%          | 60.80%          | 34.03%          | 26.27%          | 36.00%          | 32.37%          | 13.02%          | 31.67%          |
| 2022       | -34.49%         | -47.23%         | 23.76%          | -43.10%         | -37.12%         | -30.49%         | -16.42%         | -14.88%         | -25.89%         |
| 2023       | 109.03%         | 115.46%         | 103.44%         | 91.76%          | 98.73%          | 77.58%          | 63.25%          | 67.97%          | 56.53%          |
| 2024       | 7.57%           | 22.18%          | -11.78%         | -20.50%         | -13.84%         | 47.37%          | -21.34%         | -2.66%          | 28.77%          |
| 2025       | 57.11%          | 96.03%          | 22.44%          | 100.15%         | 128.59%         | 109.77%         | 85.03%          | 98.93%          | 69.15%          |
| 2026 (YTD) | 31.18%          | 100.93%         | 180.64%         | 76.63%          | 87.61%          | 222.12%         | 51.11%          | 57.75%          | 215.65%         |

### Benchmark Comparison Summary vs QQQ

This table compares each strategy combination with QQQ using the same non-overlapping holding-period path.

|   Top N |   Holding Months | Avg Strategy Yearly Return   | Avg QQQ Yearly Return   | Avg Excess Return   | Beat Rate vs QQQ   | Best Excess   | Worst Excess   |
|--------:|-----------------:|:-----------------------------|:------------------------|:--------------------|:-------------------|:--------------|:---------------|
|       1 |                1 | 50.14%                       | 21.40%                  | 28.74%              | 63.64%             | 120.14%       | -36.29%        |
|       1 |                2 | 74.75%                       | 21.56%                  | 53.19%              | 63.64%             | 217.59%       | -50.61%        |
|       1 |                3 | 114.55%                      | 22.47%                  | 92.08%              | 81.82%             | 645.89%       | -56.17%        |
|       2 |                1 | 58.34%                       | 21.40%                  | 36.95%              | 63.64%             | 215.50%       | -47.99%        |
|       2 |                2 | 69.91%                       | 21.56%                  | 48.35%              | 63.64%             | 306.84%       | -41.33%        |
|       2 |                3 | 80.73%                       | 22.47%                  | 58.26%              | 90.91%             | 265.13%       | -25.96%        |
|       3 |                1 | 51.33%                       | 21.40%                  | 29.94%              | 72.73%             | 183.72%       | -48.83%        |
|       3 |                2 | 59.44%                       | 21.56%                  | 37.88%              | 72.73%             | 238.52%       | -30.15%        |
|       3 |                3 | 68.28%                       | 22.47%                  | 45.82%              | 81.82%             | 194.22%       | -11.58%        |

### Summary

|   Momentum Window |   Top N |   Holding Months |   Trades | Avg Return   | Median Return   | Win Rate   | Best Return   | Worst Return   |
|------------------:|--------:|-----------------:|---------:|:-------------|:----------------|:-----------|:--------------|:---------------|
|                 6 |       1 |                1 |      131 | 4.23%        | 1.61%           | 55.73%     | 81.29%        | -41.01%        |
|                 6 |       1 |                2 |      130 | 10.49%       | 6.89%           | 61.54%     | 132.93%       | -40.06%        |
|                 6 |       1 |                3 |      129 | 16.11%       | 7.57%           | 60.47%     | 164.48%       | -48.77%        |
|                 6 |       2 |                1 |      131 | 3.75%        | 1.74%           | 59.54%     | 46.17%        | -29.79%        |
|                 6 |       2 |                2 |      130 | 8.98%        | 5.52%           | 65.38%     | 132.48%       | -34.91%        |
|                 6 |       2 |                3 |      129 | 14.12%       | 9.88%           | 68.22%     | 144.33%       | -38.19%        |
|                 6 |       3 |                1 |      131 | 3.56%        | 2.01%           | 58.02%     | 54.71%        | -36.54%        |
|                 6 |       3 |                2 |      130 | 8.32%        | 7.10%           | 66.92%     | 127.56%       | -39.24%        |
|                 6 |       3 |                3 |      129 | 12.21%       | 8.40%           | 71.32%     | 132.70%       | -33.11%        |

### Latest Top-3 Monthly Selections

This table shows the latest Top-3 monthly selections, their momentum values, and the realized 1M / 2M / 3M holding returns for each selected stock.

| Decision Month   | Decision Date   | Top 1   | Top 1 Momentum   | Top 1 1M Return   | Top 1 2M Return   | Top 1 3M Return   | Top 2   | Top 2 Momentum   | Top 2 1M Return   | Top 2 2M Return   | Top 2 3M Return   | Top 3   | Top 3 Momentum   | Top 3 1M Return   | Top 3 2M Return   | Top 3 3M Return   | Avg Momentum   |
|:-----------------|:----------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:---------------|
| 2025-12          | 2025-12-01      | MU      | 18.01%           | 31.23%            | 82.14%            | 71.69%            | INTC    | 14.21%           | -1.57%            | 21.99%            | 13.72%            | AMD     | 13.90%           | 1.69%             | 12.06%            | -9.62%            | 15.38%         |
| 2026-01          | 2026-01-02      | WDC     | 20.98%           | 43.97%            | 43.89%            | 58.70%            | MU      | 19.36%           | 38.80%            | 30.83%            | 16.67%            | STX     | 13.30%           | 50.57%            | 31.99%            | 47.41%            | 17.88%         |
| 2026-02          | 2026-02-02      | MU      | 28.02%           | -5.74%            | -15.94%           | 23.90%            | WDC     | 24.99%           | -0.06%            | 10.23%            | 59.76%            | STX     | 20.61%           | -12.34%           | -2.10%            | 68.19%            | 24.54%         |
| 2026-03          | 2026-03-02      | MU      | 24.90%           | -10.82%           | 31.45%            | 151.03%           | WDC     | 23.82%           | 10.29%            | 59.85%            | 102.33%           | LRCX    | 16.95%           | -3.78%            | 11.27%            | 37.45%            | 21.89%         |
| 2026-04          | 2026-04-01      | WDC     | 15.59%           | 44.94%            | 83.45%            | 101.03%           | MU      | 14.14%           | 47.40%            | 181.50%           | 180.63%           | STX     | 10.29%           | 71.80%            | 117.73%           | 116.45%           | 13.34%         |
| 2026-05          | 2026-05-01      | SNDK    | 41.75%           | 48.39%            | 71.21%            | 8.51%             | STX     | 21.69%           | 26.73%            | 25.99%            | 14.41%            | INTC    | 21.64%           | 9.75%             | 27.50%            | -8.65%            | 28.36%         |
| 2026-06          | 2026-06-01      | SNDK    | 49.56%           | 15.37%            | -26.88%           | -12.75%           | MU      | 31.97%           | -0.31%            | -19.88%           | -9.84%            | STX     | 25.86%           | -0.59%            | -9.73%            | -11.29%           | 35.80%         |
| 2026-07          | 2026-07-01      | SNDK    | 46.96%           | -36.62%           | -24.37%           | -12.03%           | MU      | 26.72%           | -19.63%           | -9.56%            | 6.32%             | INTC    | 26.01%           | -28.36%           | -29.96%           | -5.53%            | 33.23%         |
| 2026-08          | 2026-08-03      | ALAB    | 20.82%           | -12.81%           | 11.02%            | -28.46%           | ARM     | 20.69%           | -1.77%            | 22.29%            | -17.68%           | MRVL    | 19.61%           | 8.57%             | 38.34%            | -11.52%           | 20.38%         |
| 2026-09          | 2026-09-01      | ALAB    | 22.18%           | 27.33%            | -17.95%           | -19.14%           | SNDK    | 21.62%           | 16.32%            | -30.05%           | -51.14%           | MRVL    | 20.58%           | 27.42%            | -18.51%           | -26.94%           | 21.46%         |
| 2026-10          | 2026-10-01      | ALAB    | 28.70%           | -35.56%           | -36.50%           |                   | MU      | 24.75%           | -24.03%           | -33.32%           |                   | INTC    | 22.94%           | -50.02%           | -47.88%           |                   | 25.46%         |
| 2026-11          | 2026-11-02      | CRWD    | 16.01%           | -3.66%            |                   |                   | PANW    | 14.03%           | 13.04%            |                   |                   | DDOG    | 13.28%           | -14.45%           |                   |                   | 14.44%         |

_Note: The ranking is still recomputed using the Nasdaq-100 universe effective at each decision date. Universe audit fields are kept in `output/momentum_grid_detail.csv`, but are intentionally omitted here to keep the README readable._

## 7-Month Momentum Strategy

### Backtest Yearly Compounded Returns

The table below uses non-overlapping compounding paths starting from January.
Hold 1M compounds monthly decisions Jan through Dec, Hold 2M compounds Jan/Mar/May/Jul/Sep/Nov decisions, and Hold 3M compounds Jan/Apr/Jul/Oct decisions.
The current year is labelled YTD when it is incomplete.

| Year       | Top 1 Hold 1M   | Top 1 Hold 2M   | Top 1 Hold 3M   | Top 2 Hold 1M   | Top 2 Hold 2M   | Top 2 Hold 3M   | Top 3 Hold 1M   | Top 3 Hold 2M   | Top 3 Hold 3M   |
|:-----------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|:----------------|
| 2016       | 150.27%         | 123.47%         | 166.71%         | 57.74%          | 38.03%          | 67.26%          | 66.02%          | 52.80%          | 49.62%          |
| 2017       | 32.53%          | -5.87%          | 19.88%          | 35.25%          | 30.72%          | 38.66%          | 47.24%          | 57.26%          | 53.28%          |
| 2018       | 8.36%           | -32.70%         | -16.14%         | 0.31%           | -27.17%         | -31.00%         | 7.96%           | -14.94%         | -13.34%         |
| 2019       | 123.14%         | 104.66%         | 76.13%          | 83.79%          | 54.73%          | 48.51%          | 46.59%          | 31.86%          | 41.66%          |
| 2020       | 895.58%         | 895.58%         | 288.16%         | 208.79%         | 319.14%         | 247.96%         | 201.71%         | 234.30%         | 160.25%         |
| 2021       | 86.15%          | 47.01%          | 60.80%          | 24.94%          | 10.10%          | 8.81%           | -4.34%          | 1.07%           | 8.03%           |
| 2022       | -46.55%         | -55.94%         | -59.27%         | -30.12%         | -28.76%         | -25.97%         | -35.15%         | -25.05%         | -34.63%         |
| 2023       | 55.56%          | 35.23%          | 52.54%          | 56.05%          | 60.83%          | 34.43%          | 42.04%          | 43.20%          | 40.62%          |
| 2024       | -29.12%         | 11.42%          | -21.31%         | 0.49%           | 32.17%          | 29.58%          | 15.52%          | 67.61%          | 20.10%          |
| 2025       | 57.11%          | 96.03%          | 22.44%          | 42.75%          | 129.32%         | 40.69%          | 95.53%          | 116.08%         | 87.35%          |
| 2026 (YTD) | 94.83%          | 99.56%          | 180.64%         | 68.67%          | 87.87%          | 222.12%         | 52.35%          | 86.65%          | 183.60%         |

### Benchmark Comparison Summary vs QQQ

This table compares each strategy combination with QQQ using the same non-overlapping holding-period path.

|   Top N |   Holding Months | Avg Strategy Yearly Return   | Avg QQQ Yearly Return   | Avg Excess Return   | Beat Rate vs QQQ   | Best Excess   | Worst Excess   |
|--------:|-----------------:|:-----------------------------|:------------------------|:--------------------|:-------------------|:--------------|:---------------|
|       1 |                1 | 129.81%                      | 21.40%                  | 108.41%             | 72.73%             | 851.68%       | -56.61%        |
|       1 |                2 | 119.86%                      | 21.56%                  | 98.30%              | 54.55%             | 851.68%       | -39.66%        |
|       1 |                3 | 70.05%                       | 22.47%                  | 47.59%              | 54.55%             | 244.25%       | -48.80%        |
|       2 |                1 | 49.88%                       | 21.40%                  | 28.48%              | 81.82%             | 164.88%       | -27.00%        |
|       2 |                2 | 64.27%                       | 21.56%                  | 42.71%              | 72.73%             | 275.24%       | -25.72%        |
|       2 |                3 | 61.91%                       | 22.47%                  | 39.45%              | 72.73%             | 204.05%       | -29.55%        |
|       3 |                1 | 48.68%                       | 21.40%                  | 27.28%              | 63.64%             | 157.80%       | -34.82%        |
|       3 |                2 | 59.17%                       | 21.56%                  | 37.61%              | 63.64%             | 190.40%       | -29.42%        |
|       3 |                3 | 54.23%                       | 22.47%                  | 31.76%              | 54.55%             | 162.16%       | -22.46%        |

### Summary

|   Momentum Window |   Top N |   Holding Months |   Trades | Avg Return   | Median Return   | Win Rate   | Best Return   | Worst Return   |
|------------------:|--------:|-----------------:|---------:|:-------------|:----------------|:-----------|:--------------|:---------------|
|                 7 |       1 |                1 |      131 | 6.00%        | 3.38%           | 60.31%     | 81.29%        | -36.62%        |
|                 7 |       1 |                2 |      130 | 12.31%       | 7.62%           | 61.54%     | 132.93%       | -40.06%        |
|                 7 |       1 |                3 |      129 | 16.04%       | 7.57%           | 59.69%     | 164.48%       | -61.25%        |
|                 7 |       2 |                1 |      131 | 3.70%        | 2.72%           | 61.83%     | 46.17%        | -35.80%        |
|                 7 |       2 |                2 |      130 | 8.36%        | 4.98%           | 63.85%     | 132.48%       | -39.58%        |
|                 7 |       2 |                3 |      129 | 12.23%       | 8.08%           | 66.67%     | 144.33%       | -39.04%        |
|                 7 |       3 |                1 |      131 | 3.46%        | 2.42%           | 62.60%     | 54.71%        | -37.16%        |
|                 7 |       3 |                2 |      130 | 7.48%        | 5.35%           | 63.85%     | 127.56%       | -45.72%        |
|                 7 |       3 |                3 |      129 | 10.97%       | 7.44%           | 73.64%     | 132.70%       | -33.88%        |

### Latest Top-3 Monthly Selections

This table shows the latest Top-3 monthly selections, their momentum values, and the realized 1M / 2M / 3M holding returns for each selected stock.

| Decision Month   | Decision Date   | Top 1   | Top 1 Momentum   | Top 1 1M Return   | Top 1 2M Return   | Top 1 3M Return   | Top 2   | Top 2 Momentum   | Top 2 1M Return   | Top 2 2M Return   | Top 2 3M Return   | Top 3   | Top 3 Momentum   | Top 3 1M Return   | Top 3 2M Return   | Top 3 3M Return   | Avg Momentum   |
|:-----------------|:----------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:--------|:-----------------|:------------------|:------------------|:------------------|:---------------|
| 2025-12          | 2025-12-01      | MU      | 19.19%           | 31.23%            | 82.14%            | 71.69%            | AMD     | 14.57%           | 1.69%             | 12.06%            | -9.62%            | APP     | 14.55%           | -0.85%            | -22.55%           | -30.57%           | 16.10%         |
| 2026-01          | 2026-01-02      | WDC     | 21.21%           | 43.97%            | 43.89%            | 58.70%            | MU      | 19.90%           | 38.80%            | 30.83%            | 16.67%            | INSM    | 15.19%           | -13.06%           | -17.39%           | -6.92%            | 18.76%         |
| 2026-02          | 2026-02-02      | WDC     | 24.27%           | -0.06%            | 10.23%            | 59.76%            | MU      | 22.14%           | -5.74%            | -15.94%           | 23.90%            | STX     | 18.63%           | -12.34%           | -2.10%            | 68.19%            | 21.68%         |
| 2026-03          | 2026-03-02      | MU      | 23.20%           | -10.82%           | 31.45%            | 151.03%           | WDC     | 21.41%           | 10.29%            | 59.85%            | 102.33%           | STX     | 15.90%           | 11.68%            | 91.87%            | 143.17%           | 20.17%         |
| 2026-04          | 2026-04-01      | WDC     | 21.88%           | 44.94%            | 83.45%            | 101.03%           | MU      | 19.80%           | 47.40%            | 181.50%           | 180.63%           | STX     | 16.12%           | 71.80%            | 117.73%           | 116.45%           | 19.27%         |
| 2026-05          | 2026-05-01      | SNDK    | 45.91%           | 48.39%            | 71.21%            | 8.51%             | INTC    | 19.97%           | 9.75%             | 27.50%            | -8.65%            | WDC     | 19.79%           | 26.58%            | 38.70%            | 22.21%            | 28.56%         |
| 2026-06          | 2026-06-01      | SNDK    | 42.70%           | 15.37%            | -26.88%           | -12.75%           | MU      | 27.76%           | -0.31%            | -19.88%           | -9.84%            | LITE    | 27.50%           | -11.47%           | -13.82%           | -3.98%            | 32.65%         |
| 2026-07          | 2026-07-01      | SNDK    | 44.68%           | -36.62%           | -24.37%           | -12.03%           | MU      | 27.36%           | -19.63%           | -9.56%            | 6.32%             | STX     | 22.09%           | -9.19%            | -10.77%           | 3.40%             | 31.37%         |
| 2026-08          | 2026-08-03      | SNDK    | 35.02%           | 19.32%            | 38.79%            | -16.53%           | MU      | 20.10%           | 12.53%            | 32.30%            | 0.51%             | STX     | 19.81%           | -1.74%            | 13.87%            | -28.50%           | 24.98%         |
| 2026-09          | 2026-09-01      | MRVL    | 18.04%           | 27.42%            | -18.51%           | -26.94%           | SNDK    | 17.54%           | 16.32%            | -30.05%           | -51.14%           | ARM     | 17.48%           | 24.50%            | -16.20%           | -23.57%           | 17.69%         |
| 2026-10          | 2026-10-01      | ALAB    | 22.91%           | -35.56%           | -36.50%           |                   | MRVL    | 21.55%           | -36.05%           | -42.67%           |                   | SNDK    | 20.86%           | -39.86%           | -57.99%           |                   | 21.78%         |
| 2026-11          | 2026-11-02      | ALAB    | 19.52%           | -1.45%            |                   |                   | MU      | 17.79%           | -12.24%           |                   |                   | AMD     | 16.18%           | -0.67%            |                   |                   | 17.83%         |

_Note: The ranking is still recomputed using the Nasdaq-100 universe effective at each decision date. Universe audit fields are kept in `output/momentum_grid_detail.csv`, but are intentionally omitted here to keep the README readable._


## How to Run

```bash
pip install -r requirements.txt
python run_all.py
```

Generated outputs are saved in `output/`.

Important output files:

- `data/nasdaq100_current_tickers.csv`: current Nasdaq-100 list downloaded from Wikipedia.
- `data/nasdaq100_component_changes.csv`: component changes parsed from Wikipedia.
- `data/nasdaq100_all_historical_tickers.csv`: all current, added, and removed tickers used for price downloads.
- `output/momentum_grid_detail.csv`: full monthly selections, effective universe date, selected stocks, momentum, and holding returns.
- `output/yearly_compounded_returns.csv`: annual compounded return table for all 3/4/5/6/7-month momentum windows.
- `output/momentum_grid_summary.csv`: strategy summary statistics.
- `output/benchmark_comparison_summary.csv`: QQQ comparison summary.
