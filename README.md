# Gold Price Future Predictions

An LSTM that looks at the last 60 trading days of the gold price (USD per ounce) and predicts the next day and the next 7 days.

Everything is in `Gold Price Predictions.ipynb`, the data (daily Open, High, Low and Price from January 2013 to 30 December 2022) is in the repo.

## Results on 2022 (average error in dollars)

"No change" = tomorrow's price is today's price. Gold moves very little from one day to the next so that's what the model has to beat.

| | LSTM | No change |
|---|---|---|
| next day, 1 variable (Price) | $13.18 | $13.19 |
| next day, 4 variables (Open, High, Low, Price) | $13.22 | $13.19 |
| next 7 days, 1 variable | $25.82 | $25.81 |
| next 7 days, 4 variables | $25.82 | $25.81 |

The LSTM ends up as good as "no change" but not better. The daily price behaves almost like a random walk, so the last price is the best guess the model can find, and the predictions after the data ends are nearly flat (about $1,825 to $1,835).

## Notes

- trained on 2013 to 2020, 2021 is for early stopping, 2022 is the test
- the model predicts how much the price changes from the last day, not the price itself
- errors are in dollars, about 0.7% of the price for the next day and 1.4% for 7 days ahead
- Open, High and Low are almost the same as the price, so 4 variables don't help over 1
- the 30 day forecast feeds each predicted day back in as input
- the dates after the data are trading days (weekends skipped)
- seeds are fixed so a rerun gives the same numbers, the full notebook takes about 3 minutes on a laptop CPU
