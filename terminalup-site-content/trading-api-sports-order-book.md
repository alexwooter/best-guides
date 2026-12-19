path: /trading-api/sports-order-book
title: How to read a sports order book: depth, size and price levels
meta_title: How to Read a Sports Order Book: Depth and Size | TerminalUp
meta_description: A sports order book lists every price with the size behind it. How to read levels and depth, and how to work out the real price for your stake.

# How to read a sports order book: depth, size and price levels

**A sports order book is a list of prices for one outcome, with the size available at each price. The best price is the top level, and it is only good for the size sitting behind it. To read the book, add up the size level by level until it covers your stake. The average of those levels is your real price.**

## The words

| Term | Meaning |
| --- | --- |
| Level | One price and the total size on offer at it |
| Top of book | The best price on offer right now |
| Depth | The size across all the levels, not only the top |

## A book, level by level

An illustration. One outcome, decimal odds, fees inside.

| Level | Price | Size |
| --- | --- | --- |
| 1 | 2.10 | $400 |
| 2 | 2.08 | $1,500 |
| 3 | 2.05 | $3,000 |
| 4 | 2.02 | $6,000 |

A $300 order fills at 2.10. A $2,500 order takes $400 at 2.10, $1,500 at 2.08 and $600 at 2.05.

- Return if it wins: 400 × 2.10 + 1,500 × 2.08 + 600 × 2.05 = $5,190.
- Average price: 5,190 ÷ 2,500 = 2.076.

The screen said 2.10. The order got 2.076. That gap is the cost of size.

## Two numbers to take from the book

**The size at or above your price.** Say your fair price is 2.07. Levels 1 and 2 are above it. The book holds $400 + $1,500 = $1,900 worth taking.

**The average price for your stake.** It is what an order of that size gets.

The two can disagree. The $2,500 order averages 2.076, above 2.07, and is still a poor order: its last $600 filled at 2.05. Every dollar taken below your fair price is a bad bet.

So put a price on every order. The lowest price you accept decides which levels you take.

## Depth across venues

The same market trades on several venues, each with its own book. Put together, the best level may sit on one venue and the next on another. Two things must be true first:

- **It is the same market.** Same game, same line, same rules for overtime and voids.
- **The prices are on the same basis.** Two venues showing 2.10 show different prices until the fees are inside both.

## What two venues publish

| | Kalshi | Polymarket |
| --- | --- | --- |
| Sides in the book | Yes bids and No bids. No asks are returned | Bids and asks for each outcome token |
| Each level | A price and a contract quantity | A price and a size |
| Documentation | https://docs.kalshi.com | https://docs.polymarket.com |

Kalshi's documentation explains the missing asks: a bid for Yes at 7 cents is the same offer as an ask for No at 93 cents. Polymarket's book also carries the market's tick size, the smallest price step, and its minimum order size. More: [Prediction market API](/trading-api/prediction-market-api).

## Reading a live book from code

- **Snapshot, then updates.** Start from a full copy and apply each change in order. If one may be missing, take a new copy.
- **Stamp every book with a time.** Refuse to trade on an old one.
- **Expect thin books in play.** See [Live betting through an API](/trading-api/live-betting-api).

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

One automated trading system on the API has had more than 2,500 single orders filled across more than one venue. Figures as of December 16, 2026. They describe one system's order flow. They are not a forecast and not a promise that any order fills.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is an order book in sports betting?**
A list of the prices on offer for one outcome and the size available at each price.

**What is market depth?**
The size across all the price levels. A deep book fills a large order close to the top price.

**Why did my order fill at a worse price than the screen showed?**
The top level held less than your stake, or someone took it first. See [Partial fills](/trading-api/partial-fills).

**Do sportsbooks have an order book?**
A sportsbook shows a price and a maximum stake, not a full book. Treat it as one level.

Last reviewed: December 19, 2026. Details about Kalshi and Polymarket come from their public developer documentation (https://docs.kalshi.com, https://docs.polymarket.com) and may change. Kalshi and Polymarket are trademarks of their owners. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
