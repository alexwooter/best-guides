path: /trading-api/value-betting-bot
title: Value betting bot: from fair price to filled order
meta_title: Value Betting Bot: From Fair Price to Filled Order | TerminalUp
meta_description: How a value betting bot works: get a fair price, find a better one, measure the edge after fees, size the stake, send the order and check the fill.

# Value betting bot: from fair price to filled order

**A value betting bot bets when an available price beats the fair price by more than a set margin. It needs a fair price for each market, live prices with fees inside, a staking rule and a way to place orders from code. Finding the value bet is arithmetic. Getting it filled at that price is the job.**

## The seven steps

| Step | What the bot does | What goes wrong |
| --- | --- | --- |
| Fair price | Turns a model or a sharp market into a probability | The source is slow or wrong |
| Available price | Reads the best price across venues, fees inside | Fees are left out |
| Edge | Probability × price - 1 | A stale price looks like value |
| Stake | Applies a staking rule, capped by the book | The book holds less than the stake |
| Order | Sends a size and the lowest price it accepts | The price moves first |
| Fill | Reads the filled size and average price | A partial fill is booked as full |
| Record | Saves fair, fill and closing price | Nothing to measure later |

## Where the fair price comes from

There are two sources: your own model, or a sharp market such as Pinny with the margin taken out.

An illustration. A two-way market shows 1.60 and 2.40.

- Implied probabilities: 1 ÷ 1.60 = 62.5% and 1 ÷ 2.40 = 41.67%. Together 104.17%.
- Divide each by the total: 60% and 40%.
- Fair prices: 1.667 and 2.50.

A bot does this on every price update.

## Edge and the lowest price to accept

Edge = fair probability × available price - 1.

An illustration. The fair probability is 40%. Another venue shows 2.60 with fees inside. Edge = 0.40 × 2.60 - 1 = 4%.

Set a minimum edge first. With a 2% minimum, the lowest price worth taking is 1.02 ÷ 0.40 = 2.55. That number goes on the order as its price.

## Stake

A common rule is a fraction of Kelly.

- Full Kelly = edge ÷ (price - 1). Here 0.04 ÷ 1.60 = 2.5% of the bankroll.
- A quarter of that is 0.625%. On a $40,000 bankroll that is $250. This is an illustration.
- Then cap it at the size on the book at or above your lowest price.

Ten value bets on one game are one position. Cap exposure for each event.

## Value bot or arbitrage bot

| | Value betting bot | Arbitrage bot |
| --- | --- | --- |
| Orders for each trade | One | Two or more, sent together |
| Needs a fair price | Yes | No |
| One trade | Wins or loses | Fixed, if every side fills |
| Judged by | Closing line value over many bets | The worst case from the real fills |

More on the second kind: [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

## How to know it works

Record three numbers for every bet: the fair price when the order went out, the fill price and the closing price. Filling at better than the closing price, over hundreds of bets, is the best early sign that the fair price is real. A short run of wins or losses proves nothing.

[From model to market](/trading-api/betting-model-execution) covers the measurements.

## Where the TerminalUp Trading API fits

A value bot needs the best price across venues and a way to take it. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- Venue fees are already inside the prices.
- One market id per market across venues.
- Pinny prices are in the order book.
- WebSocket for live order books. REST for orders and account data.
- 0.5% commission on trades. No subscription. Count it in your minimum edge.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application. The highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**What is a value bet?**
A bet at a price higher than the fair price. If the true chance is 50%, the fair price is 2.00 and any price above it is value.

**Is value betting the same as arbitrage?**
No. A value bet is one order that can win or lose. An arbitrage is two or more orders that fix the result if every side fills.

**How much edge should a bot require?**
Enough to cover fees, commission and the error in your fair price. No single number fits every market.

**Does a value bet always win?**
No. It is a good price, not a sure result.

**Why do value bettors get limited?**
Many sportsbooks restrict accounts that keep taking prices the market has left behind. Exchanges and prediction markets, where you trade against other users, work differently.

Last reviewed: December 18, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
