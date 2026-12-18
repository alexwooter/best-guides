path: /trading-api/prediction-market-api
title: Prediction market API: trading sports event contracts from code
meta_title: Prediction Market API for Sports Event Contracts | TerminalUp
meta_description: How a prediction market API works for sports: event contracts, prices as probabilities, the order book, orders, fills and settlement, with worked numbers.

# Prediction market API: trading sports event contracts from code

**A prediction market API lets code trade event contracts. A sports event contract is a yes-or-no contract on an outcome, such as one team winning, that pays a fixed amount if the outcome happens and nothing if it does not. Your code finds the contract, reads its order book, sends an order at a price between 0 and 1 and reads back the fill. A price of 0.48 means the market says 48%.**

## Sportsbook terms and contract terms

| At a sportsbook | On a prediction market |
| --- | --- |
| A bet on a team to win | A Yes contract on that team winning |
| Decimal odds of 2.00 | A price of 0.50 |
| A bet against a team | Buy No, or sell Yes |
| Cash out | Sell the contract on the order book |
| The sportsbook sets the price | Traders set the price with their orders |

## The price is a probability

Decimal odds = 1 ÷ price. A price of 0.40 is odds of 2.50.

An illustration. A Yes contract that pays $1 trades at 0.48. You buy 500 contracts for $240. If the team wins, they pay $500. That is $260 more than you paid, before fees. If the team loses, they pay nothing.

Yes and No are two views of one market. A bid to buy Yes at 0.60 is the same offer as selling No at 0.40.

## What the two best-known venues publish

| | Kalshi | Polymarket |
| --- | --- | --- |
| Payout | A contract pays $1 if its outcome happens | A winning token redeems for $1 |
| Price format | Dollars, sent as text | Between $0.00 and $1.00 |
| Order book | Bids only. A Yes bid at X equals a No ask at $1.00 minus X | Bids and asks for each outcome token |
| Orders | Create, amend and cancel through the API | Every order is a limit order, signed with your own key |
| Documentation | https://docs.kalshi.com | https://docs.polymarket.com |

Trading both from code: [One API for Kalshi and Polymarket](/trading-api/kalshi-polymarket-api).

## The steps, from code

1. **Find the contract.** Each venue has its own ids. Kalshi uses tickers. Polymarket gives each market two token ids, one for Yes and one for No.
2. **Read the book.** Take the size at each price, not only the best price.
3. **Convert.** Turn the price into odds, with the venue's fee counted.
4. **Compare.** Set it against your fair price and every other venue that prices the same game.
5. **Send a limit order.** Side, number of contracts and the worst price you accept.
6. **Read the fill.** Filled contracts and average price. A partial fill is normal.
7. **Hold or sell.** Selling before the market closes is one more order.
8. **Settle.** The winning side is paid. Record it against the fill.

## What changes when the market is sports

- **The same game trades elsewhere.** Sportsbooks and betting exchanges price it in the same moment. A contract price means little until it sits next to those prices, after fees.
- **Game start changes the book.** Polymarket's documentation says outstanding limit orders on sports markets are cancelled automatically when the game begins. Learn each venue's rule.
- **Settlement rules belong to the contract.** Read how each venue treats overtime, a postponement and a void before you pair a contract with a bet somewhere else.

## One venue or several

For one prediction market, use its own API. For several, each one is its own integration, its own balance and its own set of ids. [Build venue integrations yourself, or use one trading API](/trading-api/build-vs-buy) has the cost.

## Where the TerminalUp Trading API fits

The TerminalUp Trading API is a cross-venue trading API. Code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets. Kalshi and Polymarket are both in the directory at https://terminalup.com/partners.

- One market id per market across venues.
- Venue fees are already inside the prices.
- WebSocket for live order books. REST for orders and account data.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application. The highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**What is a prediction market API?**
An API that lets code read event contract markets and trade them: market data, the order book, orders, fills and positions.

**How do I turn a contract price into odds?**
Decimal odds = 1 ÷ price. A price of 0.40 is odds of 2.50. Count the venue's fee first.

**Can I sell a contract before the game ends?**
Yes, while the market is open and there is a buyer on the book.

**Is TerminalUp a prediction market?**
No. TerminalUp is trading software. It sets no odds and never takes the other side of a trade.

Last reviewed: December 18, 2026. Details about Kalshi and Polymarket come from their public websites and developer documentation (https://docs.kalshi.com, https://kalshi.com/prediction-markets, https://docs.polymarket.com) and may change. Kalshi and Polymarket are trademarks of their owners. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
