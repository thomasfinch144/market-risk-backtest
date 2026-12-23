# Which Value at Risk method holds up?

Banks estimate how much they could lose on a very bad day. The standard measure is Value at Risk (VaR): a 99% one-day VaR is a loss that should only be exceeded on about 1 day in 100.

This project estimates VaR for a simple portfolio in three ways, then tests each one on about 19 years of real market days.

## Results

| Method | Breaches (47.6 expected) | Share of days | Standard deviations above expected | Most breaches in 250 days |
|---|---|---|---|---|
| Historical | 62 | 1.30% | 2.10 | 16 |
| Normal | 100 | 2.10% | 7.64 | 21 |
| Recent volatility | 86 | 1.81% | 5.60 | 11 |

A breach is a day when the loss was bigger than the VaR. The test covers 4,759 days.

- All three methods had more breaches than they should have.
- The historical method came closest overall, but 16 of its 62 breaches were in 2008.
- The normal method did worst, because extreme days happen more often than a normal distribution expects.
- The recent-volatility method had only 5 breaches in 2008, because it reacts quickly when markets become more volatile. It still had too many overall, as it also assumes a normal distribution.
- At their worst, all three reached the red zone of the Basel bank rules (10 or more breaches in 250 trading days).

![Daily returns from July 2008 to June 2009 with each method's VaR. The recent-volatility line drops fastest as losses grow.](chart.png)

In this chart, a bar below a line is a breach of that method.

## Which method I would trust

I would trust the recent-volatility method more. It had more breaches overall than historical simulation (86 against 62), but they were less bunched together: 5 in 2008 against 16, and at most 11 in any 250 days against 16. For a bank, repeated large losses in a short time are more dangerous than the same number spread over several years.

The method can't predict a crash, and it did no better in 2020 (10 breaches against 9), but it adapts quickly once volatility rises. Its extra breaches probably come from assuming normal returns, so my next step would be to try a distribution with fatter tails.

## Method

- **Portfolio:** 50% US shares (SPY), 30% US government bonds (TLT) and 20% gold (GLD), with the weights kept fixed every day.
- **Data:** daily prices from January 2006 to November 2026, adjusted for dividends.
- **Historical:** the 1% point of the previous 500 daily returns.
- **Normal:** a normal distribution with the mean and standard deviation of the previous 500 days.
- **Recent volatility:** a normal distribution with mean zero and an exponentially weighted variance (0.94 on the old variance, 0.06 on the latest squared return).

Each day's VaR uses only earlier days, so the test is fair.

## Limits

- This is one portfolio over one period, so another portfolio could give a different ranking.
- The 500-day window and the 0.94 weight are choices. I haven't tested others.
- The comparison with the expected number assumes that days are independent. Breaches that bunch together suggest they aren't.
- The notebook also calculates Expected Shortfall for the whole period, but I haven't backtested it.

## Run it yourself

1. Install the packages: `pip install -r requirements.txt`
2. Open `market_risk.ipynb` and run every cell.

The first cell downloads the prices from Yahoo Finance. They aren't included here because Yahoo's data is for personal use. Yahoo sometimes adjusts old prices, so your numbers could differ slightly.

## How I used AI

I wrote the risk calculations: the daily returns, the three VaR methods, Expected Shortfall, the breach counts and the backtest statistics.

Claude, an AI assistant, suggested the project, explained the methods, gave me hints and checked my work. It also wrote the set-up code (loading data, tables and charts), laid out the notebook, and drafted its text and this README, including the written findings.
