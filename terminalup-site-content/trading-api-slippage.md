path: /trading-api/slippage
title: Slippage in sports trading: how to measure it and limit it
meta_title: Slippage in Sports Betting: Measure It and Limit It | TerminalUp
meta_description: Slippage is the gap between the price you saw and the average price you got. How to split it into size and time, log it, and cap it with a limit price.

# Slippage in sports trading: how to measure it and limit it

**Slippage is the gap between the price you saw and the average price your order got. It has two causes: your stake was bigger than the size at the top price, or the price moved before the order arrived. Measure the two apart, because the fixes differ. A limit price on every order caps both.**

## One order, worked through

An illustration. One outcome, decimal odds, fees inside. Your fair chance is 49%. The bot sends $4,000 into this book:

| Price | Size | Your order takes | Expected value per $1 |
| --- | --- | --- | --- |
| 2.10 | $1,000 | $1,000 | +2.9% |
| 2.08 | $1,500 | $1,500 | +1.9% |
| 2.05 | $2,500 | $1,500 | +0.45% |
| 2.02 | $4,000 | $0 | -1.0% |

- Return if it wins: 1,000 × 2.10 + 1,500 × 2.08 + 1,500 × 2.05 = $8,295.
- Average price: 8,295 ÷ 4,000 = 2.07375.
- Slippage: 2.10 - 2.07375 = 0.02625, or 1.25% of the price.

1.25% sounds small. Next to the edge it is not. Expected value falls from +2.9% at 2.10 to +1.6% at the average. That is 44% of the edge gone.

## Two causes, two numbers

Save three prices for every order:

1. **Seen.** The top price when the bot decided.
2. **Expected.** The average price for your stake, worked out from the book when the order went out.
3. **Filled.** The average price of the fills.

Suppose the order above fills at 2.06.

| Number | How to get it | In the illustration | The fix |
| --- | --- | --- | --- |
| Size slippage | Seen - expected | 2.10 - 2.07375 = 0.02625 | Smaller stake, or more venues |
| Time slippage | Expected - filled | 2.07375 - 2.06 = 0.01375 | Less delay, or fewer fast moments |
| Total | Seen - filled | 2.10 - 2.06 = 0.04 | |

One total hides the cause. A faster server does nothing for size slippage.

## Slippage can go your way

Sometimes the price improves before the order lands. Log that too, with its sign.

Weight the average by stake. An illustration with three orders:

- $4,000 slipped 1.25%.
- $500 slipped 0%.
- $1,500 filled 0.43% better than seen.

The plain average is 0.27%. Weighted by stake it is 0.72%. The big order is where the money went.

## How to limit it

1. **Put a limit price on every order.** Never send an order that takes any price.
2. **Set the limit from your fair chance.** Lowest price = (1 + the least edge you accept) ÷ fair chance. At 1% and 49%: 1.01 ÷ 0.49 = 2.0612. The order above would stop after 2.08, with $2,500 filled at 2.088.
3. **Size to the book.** Read the size at each level first: [How to read a sports order book](/trading-api/sports-order-book).
4. **Spread the stake.** The best levels of several books beat the deep levels of one: [Splitting a large bet across venues](/trading-api/splitting-a-large-bet-across-venues).
5. **Skip the worst moments.** Right after a score, prices move faster than orders travel.

A tight limit has a cost. More orders fill in part or not at all. Track the fill rate next to the slippage.

## How two venues describe price limits

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Polymarket | All orders are limit orders. A market order is a limit order priced to execute at once. A buy at $0.55 that meets a $0.52 sell fills at $0.52. | https://docs.polymarket.com/concepts/order-lifecycle |
| Kalshi | The create order request requires a price. With immediate_or_cancel, the unfilled quantity is canceled. A fill_or_kill order that cannot fill in full trades nothing. | https://docs.kalshi.com/api-reference/orders/create-order-v2 and https://docs.kalshi.com/getting_started/order_errors |

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is slippage in sports betting?**
The gap between the price you saw and the average price your bet got.

**How do you calculate slippage?**
Price seen minus average price filled. Divide by the price seen for a percentage.

**How much slippage is too much?**
When the average price leaves less edge than your minimum. Judge it against the edge, not the price.

**Does a limit order stop slippage?**
It caps it. The order never fills below your price, but it may fill in part or not at all.

Last reviewed: January 2, 2027. Details about Polymarket and Kalshi come from their public websites (the source links above) and may change. Polymarket and Kalshi are trademarks of their owners. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
