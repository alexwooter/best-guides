path: /trading-api/splitting-a-large-bet-across-venues
title: Splitting a large bet across venues
meta_title: Splitting a Large Bet Across Venues: The Method | TerminalUp
meta_description: How to split a large bet: merge every venue's book into one ladder, take the best levels down to your limit and send the pieces together.

# Splitting a large bet across venues

**To split a large bet, put every venue's book for the same market into one ladder, with fees inside every price. Take levels from the best price down until your stake is covered or the price reaches your limit. Then send one order to each venue at the same moment. The stake gets a better average price than one book alone would give it.**

## Why one book is not enough

Every price has a size behind it. A stake larger than that size takes the next price down, then the next. On one venue a large order walks down that venue's book alone. Across venues it takes the best levels of every book first.

How levels work: [How to read a sports order book](/trading-api/sports-order-book).

## Step 1: one ladder from every book

An illustration. One outcome, decimal odds, fees inside. The stake is $10,000 and the lowest price you accept is 2.00. Exchanges A and B and sportsbook C show the market. Every level, best price first:

| Price | Venue | Size | Running total |
| --- | --- | --- | --- |
| 2.10 | A | $1,500 | $1,500 |
| 2.08 | B | $2,000 | $3,500 |
| 2.06 | A | $2,500 | $6,000 |
| 2.05 | C | $2,000 | $8,000 |
| 2.04 | B | $3,000 | $11,000 |
| 2.02 | A | $4,000 | $15,000 |
| 2.00 | B | $5,000 | $20,000 |
| 1.98 | A | $6,000 | $26,000 |

A sportsbook shows one price and a maximum stake. It goes into the ladder as one level.

## Step 2: take levels down to your limit

The stake is covered inside the fifth level: all of the first four, then $2,000 of the fifth.

- Return if it wins: 1,500 × 2.10 + 2,000 × 2.08 + 2,500 × 2.06 + 2,000 × 2.05 + 2,000 × 2.04 = $20,640.
- Average price: 20,640 ÷ 10,000 = 2.064.

The same $10,000 on exchange A alone takes its first three levels and $2,000 of the fourth.

- Return if it wins: 1,500 × 2.10 + 2,500 × 2.06 + 4,000 × 2.02 + 2,000 × 1.98 = $20,340.
- Average price: 20,340 ÷ 10,000 = 2.034.

Same stake, same outcome. The split returns $300 more if it wins. On A alone the last $2,000 fills at 1.98, below your limit.

## Step 3: send the pieces together

Three orders: $4,000 to A at 2.06 or better, $4,000 to B at 2.04 or better and $2,000 to C at 2.05.

Send all three at the same moment. Sent one after another, the first fill is news. Other traders see it, and prices on the other venues can move before your next order lands.

## What goes wrong

- **A piece part fills.** Someone took the level first. Handle the rest by a rule set in advance: [Partial fills](/trading-api/partial-fills).
- **It is not the same market.** Same game, same line, same rules for overtime and voids. Check before the pieces go out.
- **The prices are on different bases.** A ladder built from headline odds puts the levels in the wrong order.
- **The money is in the wrong place.** A piece cannot be larger than the balance behind it.

## When the books are too thin

In the illustration the ladder holds $20,000 at 2.00 or better. A $30,000 stake cannot all go on at your price. Take the $20,000, then wait for the books to refill. A bigger stake does not put more size on the book.

## Where the TerminalUp Trading API fits

Splitting on your own means an integration, an account and a balance at every venue. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues. The ladder needs no table of team names.
- Venue fees are already inside the prices. Levels from different venues compare as they are.
- 0.5% commission on trades. No subscription.

One automated trading system on the API has had more than 2,500 single orders filled across more than one venue. Figures as of December 16, 2026. They describe one system's order flow. They are not a forecast and not a promise that any order fills.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**How do you place a large bet without moving the price?**
Spread it. Take the best levels on several venues at the same moment, so no one book carries it all.

**Should the pieces go out together or one at a time?**
Together. A fill on one venue can move the price on the others.

**What if one piece does not fill?**
The position is smaller than planned. Record what filled. Do not chase the rest below your limit.

**Does splitting guarantee a better price?**
No. Books move while orders travel. It never guarantees a fill.

Last reviewed: December 24, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
