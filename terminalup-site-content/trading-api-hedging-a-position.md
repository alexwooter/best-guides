path: /trading-api/hedging-a-position
title: Hedging a position through an API
meta_title: Hedging a Position Through an API: Formulas and Bot Rules | TerminalUp
meta_description: A hedge is an order on the other side of a position you hold. The stake formulas, what a hedge costs and the rules a bot needs, with worked numbers.

# Hedging a position through an API

**To hedge a position, place an order on the other side of the market you already hold. For the same result whichever side wins, the hedge stake is your stake times your price, divided by the hedge price. Through an API a bot reads its filled position, reads the live book for the other side, sizes the hedge and sends it. A hedge lowers risk and costs expected value.**

## Three hedges and their stakes

| Goal | Hedge stake | What you get |
| --- | --- | --- |
| The same result on both sides | Stake × price ÷ hedge price | A fixed gain or a fixed loss |
| Stake back if the hedge side wins | Stake ÷ (hedge price - 1) | Zero on one side, a gain on the other |
| Less risk, some upside kept | Any smaller amount | A smaller swing both ways |

## Worked numbers

An illustration. You hold $1,000 at 3.00 on side A. The game moves your way and side B is now 2.10.

- Same result: 1,000 × 3.00 ÷ 2.10 = $1,428.57 on B.
- Stake back: 1,000 ÷ (2.10 - 1) = $909.09 on B.

| Hedge on B at 2.10 | If A wins | If B wins |
| --- | --- | --- |
| None | +$2,000 | -$1,000 |
| $700 | +$1,300 | -$230 |
| $909.09 | +$1,090.91 | $0 |
| $1,428.57 | +$571.43 | +$571.43 |

Each cell is the return less everything staked.

## When the price went the wrong way

The same formula cuts a loss. An illustration. You hold $1,000 at 2.00 on A. The market moves against you and B is now 1.60.

- Hedge: 1,000 × 2.00 ÷ 1.60 = $1,250 on B.
- Either result returns $2,000 against $2,250 staked. A loss of $250.

The bot has swapped a possible loss of $1,000 for a certain loss of $250.

## What a hedge costs

A hedge is a bet of its own. At a price worse than fair it has negative expected value.

An illustration. Your model says the fair price for B is 2.20. The book shows 2.10.

- Expected value of each $1 on B: 2.10 ÷ 2.20 - 1 = -4.55%.
- On the $1,428.57 hedge: 1,428.57 × 4.55% = about $65.

Locking in $571.43 cost about $65 of expected value. Decide it by a rule:

- **The position is too large.** The stake is now over your limit. See [Kelly staking](/trading-api/kelly-staking).
- **The model changed its mind.** The fair price no longer supports the position.

## Lay or sell instead

On a betting exchange you can lay the outcome you backed. On a prediction market you can sell the contracts you hold. Illustrations, before fees:

- **Lay.** $1,000 at 3.00, then lay at 1.90. Lay stake: 1,000 × 3.00 ÷ 1.90 = $1,578.95. Either result is +$578.95.
- **Sell.** 1,000 contracts bought at 33 cents and sold at 52 cents. 1,000 × (0.52 - 0.33) = $190 whatever happens.

## The steps for a bot

1. **Read the position from fills.** Filled size and average price, not the request. See [Partial fills](/trading-api/partial-fills).
2. **Read the book for the other side.** Take the average price for your size, not the best price alone.
3. **Size the hedge** from that average price.
4. **Send it with a worst price.**
5. **Read the fill and work it out again.** A hedge that part fills leaves a position.

Write the trigger before the game. Use [fee-adjusted prices](/trading-api/fee-adjusted-prices) in every formula. Do not count on the hedge being there: in play, markets suspend at the moment you most want out.

## Where the TerminalUp Trading API fits

The best price for a hedge is often on a different venue from the position. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues, so the bot finds the other side without matching names.
- WebSocket for live order books. REST for orders and account data.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription. Count it in the cost of the hedge.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**How do I calculate a hedge bet?**
Hedge stake = stake × price ÷ hedge price. $1,000 at 3.00 hedged at 2.10 needs $1,428.57 and returns the same on both sides.

**Is hedging the same as arbitrage?**
No. An arbitrage sends both sides at once. A hedge comes later and changes a position you already hold.

**Does hedging guarantee a profit?**
No. It fixes the result only if the hedge fills in full at the price you used. If the price moved against you, it fixes a loss.

**Should a bot hedge every time it can lock in a gain?**
No. A hedge at a worse-than-fair price costs expected value.

Last reviewed: December 22, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
