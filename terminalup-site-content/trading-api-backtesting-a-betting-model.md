path: /trading-api/backtesting-a-betting-model
title: Backtesting a betting model against closing prices
meta_title: Backtesting a Betting Model Against Closing Prices | TerminalUp
meta_description: How to backtest a sports betting model against the closing line: the data to save, the steps and the mistakes that flatter a test, with worked numbers.

# Backtesting a betting model against closing prices

**To backtest a betting model, run it over past events with only the data it would have had at the time, record the price it would have taken, and compare that price with the closing price with the margin taken out. A model that beats the fair close across hundreds of bets is finding good prices. Profit in a backtest proves much less, because results swing far more than prices do.**

## What the test needs

| Data | Why |
| --- | --- |
| The model's inputs, as they stood at decision time | So the model cannot see the future |
| The price and size on offer at decision time | The bet that could have been placed |
| The closing price, both sides | To take out the margin |
| The result | For profit, read last |

## The steps

1. **Split the history.** Fit the model on the early part. Test on the rest.
2. **Fix the rules first.** Write down the decision time, the edge threshold and the stake rule before the test runs.
3. **Walk forward.** Work out each fair price from data dated before the decision time.
4. **Bet by the rule.** Take the price when it beats the fair price by the threshold. See [Value betting bot](/trading-api/value-betting-bot).
5. **Score against the close.** Closing line value (CLV) is the price taken ÷ the fair closing price - 1. See [Closing line value](/trading-api/closing-line-value).
6. **Read profit last.** After costs.

## A worked test

An illustration with three bets of $1,000 each. The prices are made up.

| Bet | Price taken | Close, both sides | Fair close | CLV | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | 2.10 | 1.95 and 1.95 | 2.000 | +5.0% | Lost |
| 2 | 1.80 | 1.74 and 2.20 | 1.791 | +0.5% | Won |
| 3 | 2.50 | 2.60 and 1.55 | 2.677 | -6.6% | Won |

- Average CLV: (5.0 + 0.5 - 6.6) ÷ 3 = -0.4%.
- Profit: -1,000 + 800 + 1,500 = $1,300 on $3,000 staked.

The profit says the model works. The closing prices say it paid worse than fair. Three bets prove neither.

## Why price and not profit

An illustration. A model bets $100 at 2.00 on events it wins 52% of the time. Each bet is worth 0.52 × 100 - 0.48 × 100 = $4.

- Expected profit over 500 bets: 500 × 4 = $2,000.
- The usual swing over 500 bets, one standard deviation: about $2,234.
- Chance the 500 bets end in a loss: about 17%.

A good model fails that test about one time in six. A model with no edge at all shows a profit about 48% of the time. CLV is measured on every bet, so it separates the two sooner.

## Mistakes that flatter a backtest

- **Looking ahead.** An input dated after the decision time: a final lineup, a late injury report, the closing price itself.
- **Prices nobody could take.** A price with $50 behind it for a $1,000 stake. Use the size on offer: [How to read a sports order book](/trading-api/sports-order-book).
- **Tuning after the fact.** Try 20 thresholds and one will look good by luck. Hold back a final slice of history and run it once.
- **Assuming every order fills.** Live, some fill in part and some not at all.

## From backtest to live

A backtest is a claim. Live fills are the check.

Start small and measure the same number the same way: the average fill price against the fair close. If live CLV sits well under backtest CLV, the test used prices the market did not give.

## Where the TerminalUp Trading API fits

A backtest ends when live orders start. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues. The fill and the close match with no lookup table.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**How do I backtest a sports betting model?**
Run it over past events using only data dated before each decision. Record the price it would have taken and compare it with the fair closing price.

**Why test against the closing line and not profit?**
Profit over a few hundred bets swings more than the edge it is meant to show. The closing price is measured on every bet.

**How many bets does a backtest need?**
No fixed number. Ten say nothing. For closing line value, hundreds start to. Profit needs far more.

**Does a good backtest mean the model will profit?**
No. It is evidence that the prices were good. Live results still vary bet by bet.

Last reviewed: December 31, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
