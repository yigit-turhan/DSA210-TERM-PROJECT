# Did My Portfolio Beat the Index?

**DSA210 term project, Sabancı University, Fall 2026.**

I started investing with the Midas app in February 2026. Since then I have bought and sold stocks on both Borsa Istanbul and the US market. I want to see if picking my own stocks was worth it, or if I would have done better by simply putting the same money in the index.

## Data

- **My Midas transaction history** (since February 2026): the date, stock, buy or sell, and amount of each trade, plus dividends. It has 46 trades in 19 different stocks and ETFs.
- **Daily closing prices** of the stocks I traded, and of the BIST 100 and S&P 500 indexes. These are public and only used for comparison.

The main data is my own trades. The amounts I invested are private and are not in this repo. I only share a censored version of my trades, where the size of each trade is shown as a percentage.

## Hypotheses

1. **My portfolio's daily return is different from the index.**
   - H0: The average daily return of my portfolio is the same as the index.
   - H1: The average daily return of my portfolio is different from the index.

2. **The stocks I held longer earned more.**
   - H0: There is no relationship between how long I held a stock and its return.
   - H1: The longer I held a stock, the higher its return.

3. **I sell too early.**
   - H0: The average return of a stock in the month after I sell it is zero.
   - H1: The average return of a stock in the month after I sell it is positive.

My Turkish stocks are compared with the BIST 100 and my US stocks with the S&P 500. On days when I held both, the two indexes are weighted by how my money was split.

## Plan

- Turn my transaction history into a table with one row per trade
- Collect daily prices and calculate my portfolio's daily return
- Compare it with the index day by day
- Exploratory analysis and visualizations
- Hypothesis tests (paired t-test, Spearman correlation, one-sample t-test)
