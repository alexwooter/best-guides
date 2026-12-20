path: /trading-api/kelly-staking
title: Kelly staking in an automated betting system
meta_title: Kelly Staking in an Automated Betting System | TerminalUp
meta_description: The Kelly formula turns edge and price into a stake. How a betting bot applies it: fractional Kelly, event caps, the size on the book and costs.

# Kelly staking in an automated betting system

**Kelly staking sets each stake as a share of the bankroll: the edge divided by the price minus one. An automated system treats that number as a ceiling. It stakes a fixed fraction of Kelly, then cuts the stake to its cap for the event and to the size on the book at its price.**

## The formula

Kelly stake = edge ÷ (price - 1), as a share of the bankroll.

Edge = your probability × price - 1. The price is decimal, with fees inside. [Value betting bot](/trading-api/value-betting-bot) covers where the probability comes from.

An illustration. Your probability is 52% and the price is 2.00.

- Edge: 0.52 × 2.00 - 1 = 4%.
- Kelly: 0.04 ÷ 1.00 = 4% of the bankroll.

If the edge is zero or negative, the stake is zero.

## Same edge, different stake

| Your probability | Price | Edge | Full Kelly |
| --- | --- | --- | --- |
| 80% | 1.30 | 4% | 13.33% |
| 52% | 2.00 | 4% | 4% |
| 26% | 4.00 | 4% | 1.33% |

Kelly stakes more on short prices and less on long ones. Staking by edge alone gets both ends wrong.

## Why bots stake a fraction

The formula treats your probability as exact. It never is.

An illustration. You estimate 52% at 2.00 and stake 4%. The true chance is 51%. The true edge is 2% and the right stake was 2%. You staked double.

At double Kelly, long-run growth falls to about zero. A one-point error did that.

So most systems stake a set fraction.

| Rule | Stake on a $50,000 bankroll | Share of full Kelly growth |
| --- | --- | --- |
| Full Kelly | $2,000 | 100% |
| Half Kelly | $1,000 | About 75% |
| Quarter Kelly | $500 | About 44% |

Half the stake keeps about three quarters of the growth. This is arithmetic for the 52% and 2.00 example, not a result.

## From formula to order

| Step | Rule | Illustration |
| --- | --- | --- |
| Kelly stake | Edge ÷ (price - 1) × bankroll | 4% of $50,000 = $2,000 |
| Fraction | A quarter of Kelly | $500 |
| Event cap | 2% of the bankroll for each event, less what is already on it | $1,000 - $700 = $300 |
| Book | Size at or above your lowest price | $250 |
| Order | The smallest of the last three | $250 |

Sizing above the book does not add stake. It adds a partial fill or a worse price. See [How to read a sports order book](/trading-api/sports-order-book).

## Many bets at once

The formula sizes one bet with nothing else open. A bot always has other bets open.

- **Same game.** Ten bets on one game are one position. Cap each event.
- **Open stakes.** Count money on unsettled bets as out of the bankroll.
- **Total exposure.** Set a ceiling on all open stakes together.

## The inputs must be live

| Input | What goes wrong when it is stale |
| --- | --- |
| Price | The edge is gone and the bot still stakes |
| Costs | The edge is overstated |
| Bankroll | Stakes stay large after losses |
| Open positions | The event cap is broken |

An illustration. Costs take 1% of the stake. The 4% edge at 2.00 becomes 3%, and full Kelly falls from 4% to 3%.

Work out the stake from the current bankroll on every order. That is how Kelly cuts stakes in a losing run.

## Where the TerminalUp Trading API fits

Kelly needs a price with costs inside, the size on the book and one current bankroll. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- Venue fees are already inside the prices.
- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues.
- Positions and balance for every venue in one place.
- 0.5% commission on trades. No subscription. Count it in the edge.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is the Kelly criterion in betting?**
A formula for how much of the bankroll to stake: the edge divided by the price minus one.

**What is fractional Kelly?**
Staking a set part of the Kelly stake, such as a half or a quarter. It gives up some growth for smaller swings.

**Is full Kelly too aggressive?**
For most systems, yes. Full Kelly is only right when the probability is exact. Overestimate the edge and it overbets.

**Does Kelly apply to arbitrage?**
Not in the usual way. An arbitrage is sized by the book and by the risk that one side does not fill.

Last reviewed: December 20, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
