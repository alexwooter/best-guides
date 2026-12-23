path: /trading-api/how-betting-exchanges-match-orders
title: How betting exchanges match orders
meta_title: How Betting Exchanges Match Orders: Price, Time, Queue | TerminalUp
meta_description: A betting exchange matches each order with opposite orders at the same price or better. Price first, then time. Queues and cross matching explained.

# How betting exchanges match orders

**A betting exchange matches your order with opposite orders at your price or better. The best price goes first. At one price, the usual rule is that the earliest order goes first. Whatever does not match rests on the book until someone takes it or you cancel it. The exchange takes no side.**

## The rules in one table

| Rule | What it means |
| --- | --- |
| Price priority | The best price is matched first |
| Time priority | At one price, the earlier order is matched first |
| Price improvement | If the book beats your limit, you get the book's price |

The first two together are price-time priority, the common rule. Check each venue's rules.

## One order, matched step by step

An illustration. Decimal odds, one outcome. Three offers rest on the book.

| Offer | Price | Size | Arrived |
| --- | --- | --- | --- |
| A | 2.10 | $300 | 10:00:01 |
| B | 2.10 | $500 | 10:00:03 |
| C | 2.08 | $1,000 | 10:00:02 |

You send an order for $1,000 with a lowest price of 2.08.

1. **Price first.** 2.10 beats 2.08, so A and B go before C, though C arrived before B.
2. **Time next.** At 2.10, A arrived before B. A fills $300, then B fills $500.
3. **The rest.** The last $200 comes from C at 2.08.

Average price: (800 × 2.10 + 200 × 2.08) ÷ 1,000 = 2.096. You asked for 2.08 or better and got 2.096.

## The queue

A resting order waits in a line at its price. An illustration: you offer $500 at 2.12, and $2,000 already rests there ahead of you.

- Your order fills only after that $2,000 has matched or been cancelled.
- If $1,400 trades at 2.12 and stops, 2,000 - 1,400 = $600 is still ahead. You have no fill.
- Change your price and you join the back of a new line.

More on resting orders: [Market making vs price taking](/trading-api/market-making-vs-price-taking).

## Matching across outcomes

In a two-way market, backing one side is the same bet as laying the other. Some venues match orders across the two lists.

An illustration. A back of Player A at 2.50 implies 1 ÷ 2.50 = 40%. That leaves 60% for Player B, and 1 ÷ 0.60 = 1.667. So a back of A at 2.50 is the same bet as a lay of B at 1.667.

## How three venues describe matching

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Betfair Exchange | A bet placed at lower odds than the book shows is matched at the better price. Betfair calls this best execution. Bets also match against "virtual" bets worked out from cross-matching rules. | https://support.developer.betfair.com/hc/en-us/articles/360017675098-How-do-I-improve-the-chances-of-my-bet-being-matched and https://support.developer.betfair.com/hc/en-us/articles/115003878512-Why-are-the-prices-displayed-on-the-website-different-from-what-I-see-in-my-API-application |
| Kalshi | Queue position is set by price-time priority. The book returns Yes bids and No bids only, because a Yes bid at 7 cents is the same as a No ask at 93 cents. | https://docs.kalshi.com/api-reference/orders/get-order-queue-position and https://docs.kalshi.com/api-reference/market/get-market-orderbook |
| Polymarket | Orders are created offchain, matched by an operator and settled onchain. Price improvement goes to the taker. A buy of Yes at 60 cents and a buy of No at 40 cents match, because together they make $1.00. | https://docs.polymarket.com/concepts/order-lifecycle and https://docs.polymarket.com/concepts/prices-orderbook |

## What this means for your code

- **The top price is a queue, not a promise.** It is good for the size shown, to whoever arrives first.
- **Put a limit on every order.** Price improvement can only help you.
- **Record the matched price,** not the price you asked for. See [Partial fills](/trading-api/partial-fills).
- **Expect a delay in play.** Some venues hold a live order before it reaches the book.

## Where the TerminalUp Trading API fits

Each exchange matches on its own book, by its own rules. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**How does a betting exchange match bets?**
It pairs a back with a lay at the same price or better. Better prices go first, then earlier orders.

**What is price-time priority?**
Best price first. At the same price, earliest order first.

**What happens to the part of my bet that is not matched?**
It rests on the book at your price until it is matched or cancelled, unless your order type says otherwise.

**Can I be matched at a better price than I asked for?**
Yes, when the book beats your limit. A limit order does not match at a worse price.

Last reviewed: December 23, 2026. Details about Betfair Exchange, Kalshi and Polymarket come from their public websites (the source links above) and may change. Betfair, Kalshi and Polymarket are trademarks of their owners. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
