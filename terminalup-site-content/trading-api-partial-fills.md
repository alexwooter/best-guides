path: /trading-api/partial-fills
title: Partial fills: what they are and how a bot should handle them
meta_title: Partially Filled Order: Meaning and What a Bot Should Do | TerminalUp
meta_description: Partially filled means part of your order traded and the rest did not. What each order status means, why it happens and the rules a betting bot needs.

# Partial fills: what they are and how a bot should handle them

**A partial fill is an order that fills for less than the size it asked for. You sent $2,000 and $800 filled. It happens when the book holds less than your stake at your price, or when the price moves first. A bot should record the filled size and the average price, handle the rest by a rule written in advance, and never book the request as the result.**

## What "partially filled" means on an order

Partially filled is an order status. Some of the size has traded. The rest is still open, or was cancelled.

| Status | What it means | Your position |
| --- | --- | --- |
| Open | Nothing has traded yet | None. The whole order is still working. |
| Partially filled | Some of the size has traded | The filled size only, at its average price |
| Filled | All of the size has traded | The full size, at its average price |
| Cancelled | The unfilled part was withdrawn | Whatever filled before the cancel |
| Rejected | The venue did not accept the order | None |

Venues word these differently. The meaning is the same. Read the filled size and the remaining size, not the label.

## Why orders part fill

| Cause | What happened |
| --- | --- |
| Thin book | Less size at your price than your stake |
| A faster order | Someone took the level first |
| Price move | The market left your price mid-order |
| Suspension | The market paused, often after a score |

The first cause shows before you send. See [How to read a sports order book](/trading-api/sports-order-book).

## The numbers to record

An illustration. An order asks for $2,000 at a lowest price of 2.05. It fills $500 at 2.10 and $300 at 2.06. Then the market moves.

- Filled: 500 + 300 = $800.
- Average price: (500 × 2.10 + 300 × 2.06) ÷ 800 = 2.085.
- Left over: 2,000 - 800 = $1,200.

The position is $800 at 2.085. A bot that books $2,000 at 2.05 gets its exposure and its hedge wrong.

## What to do with the rest

- **Cancel it.** The price is gone.
- **Leave it on the book.** It may fill later, after news you have not seen.
- **Send again at a new price.** Only if your fair price still supports it.
- **Send it to another venue.** Another book may still show your price.

Pick the rule before the order goes out. A part left on the book is an open order. Count it in your exposure.

## Choose the instruction before you send

Many venues let the order itself say what happens to the unfilled part.

| Instruction | What it does | Kalshi's name | Polymarket's name |
| --- | --- | --- | --- |
| Fill or kill | All at once, or nothing | fill_or_kill | FOK |
| Immediate or cancel | Fills what it can, cancels the rest | immediate_or_cancel | FAK |
| Good till cancelled | Rests until filled or cancelled | good_till_canceled | GTC |

Polymarket lists a fourth type, GTD, which rests until a set time. Kalshi's documentation says a successful create response means the order was accepted, not that it is resting, and tells you to check the remaining count.

Fill or kill removes the partial fill and raises the chance of no fill at all.

## Partial fills in a two-sided trade

An arbitrage or a hedge needs both sides. A partial fill on one leaves a position.

An illustration. Side A is $1,000 at 2.10 and fills in full. Side B is meant to be $1,050 at 2.00. Either result would return $2,100 on $2,050 staked, a fixed $50. Side B fills only $600, so $1,600 is staked.

- If A wins: 2,100 - 1,600 = a gain of $500.
- If B wins: 600 × 2.00 - 1,600 = a loss of $400.

The fixed $50 has become a bet on side A. Size both sides to the smaller book before sending. More in [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

## Three rules for the bot

1. **Follow every order to a final state.** A late answer is not a no.
2. **Record the fill, not the request.** Filled size and average price.
3. **Cap the retries.** Set a number of tries and a worst price.

## Where the TerminalUp Trading API fits

Size that one venue lacks is often on another venue's book. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What does partially filled mean?**
Part of the order has traded and part has not. Your position is the filled part only, at its average price.

**What happens to the rest of a partially filled order?**
It follows the order's instruction. It rests on the book, or it is cancelled. Check the remaining size before you send anything else.

**What is a partial fill in betting?**
An order that fills for less than the size it asked for. The rest is cancelled, left open or sent again.

**Is a partial fill a problem?**
Not by itself. Part of a good bet is still a good bet. It is a problem when the bot records a full fill.

**How do I avoid partial fills?**
Send no more than the size on the book at your price, or use fill or kill where the venue offers it.

**Does a faster order prevent a partial fill?**
No. Speed cannot add size to a thin book, and it never guarantees a fill.

Last reviewed: December 28, 2026. Details about Kalshi and Polymarket come from their public developer documentation (https://docs.kalshi.com, https://docs.polymarket.com) and may change. Kalshi and Polymarket are trademarks of their owners. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
