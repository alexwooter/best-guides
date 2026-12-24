path: /trading-api/betting-bot-risk-limits
title: Risk limits and the stop switch: controls for a betting bot
meta_title: Betting Bot Risk Limits and the Stop Switch | TerminalUp
meta_description: The limits a betting bot needs: caps on each order, each event, the day's loss and the order rate, plus a stop switch. With worked numbers.

# Risk limits and the stop switch: controls for a betting bot

**A betting bot needs limits it cannot argue with: a cap on each order, on each event, on the day's loss and on how fast it sends. It also needs one stop switch that halts new orders and cancels open ones. A person sets the limits before the bot starts. One risk check enforces them on every order.**

## The limits

| Limit | What it caps | What it stops |
| --- | --- | --- |
| Order cap | The stake of one order | A misplaced decimal point |
| Event cap | The worst loss on one event | Ten bets on one game |
| Daily loss limit | The loss settled today | A model that has stopped working |
| Order rate | Orders sent in a minute | A loop that repeats |
| Data age | The age of the order book | A trade on an old price |

Stake size is a separate question: [Kelly staking](/trading-api/kelly-staking). The risk check sits between the strategy and the order sender: [Sports trading bot in Python](/trading-api/sports-trading-bot-python).

## Measure exposure as the worst loss

Stakes added together overstate a hedged position. Count what you lose under each result and take the worst.

An illustration. The bot holds $1,000 on the home team at 2.10 and $600 on the away team at 1.95.

- Home wins: 1,000 × 1.10 - 600 = a gain of $500.
- Away wins: 600 × 0.95 - 1,000 = a loss of $430.

The stakes total $1,600. The worst loss is $430, and that is the number the event cap checks. Count open orders as if they fill.

## What a loop costs

An illustration of a bot's own settings. A bug sends the same $500 order every 2 seconds.

- **No limits.** 30 orders a minute. $15,000 staked in the first minute.
- **An event cap of $2,000.** The fifth order is refused.
- **Orders spread over many events.** The event cap misses it. An order rate cap of 10 a minute trips the stop switch on the eleventh order, with $5,000 staked.

## The stop switch

One command, four steps.

1. **Stops new orders.** The risk check refuses everything.
2. **Cancels open orders.** Then confirms they are gone.
3. **Leaves positions alone.** Closing a position is a trade. A person decides it.
4. **Tells a person.** It stays off until a person turns it back on.

It trips by hand, and by rule: the daily loss limit is reached, market data stops, an order's result is unknown, or your records and the position report disagree.

Pull it in testing. A stop switch that has never been pulled is a guess.

## When the bot itself is gone

A crashed bot cannot cancel its own orders. Some venues offer a control in their own APIs.

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Betfair Exchange | A Heartbeat API. If heartbeats stop, Betfair attempts to cancel the customer's unmatched LIMIT bets. It does not guarantee every bet is cancelled. | https://betfair-developer-docs.atlassian.net/wiki/spaces/1smk3cen4v3lu3yomq5qye0ni/pages/2687861 |
| Kalshi | Order groups. When contracts filled in a rolling 15-second window pass the group's limit, its resting orders are cancelled and new ones are refused until it is reset. | https://docs.kalshi.com/getting_started/order_groups |
| Polymarket | An order heartbeat. After the first accepted one, the API key's open orders are queued for cancellation if heartbeats stop. Cancellation is best effort. | https://docs.polymarket.com/api-reference/trade/send-heartbeat |

A venue control is the second line. Your own stop switch is the first.

## Where the TerminalUp Trading API fits

A risk check is only as good as the numbers it reads. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Exposure on one game adds up across venues with no table of team names.
- 0.5% commission on trades. No subscription.

Keep the limits in your own code, whatever API you use.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is a stop switch on a betting bot?**
One command that halts new orders and cancels open ones. It is also called a kill switch.

**What limits should a betting bot have?**
A cap on each order and each event, a daily loss limit, an order rate cap and a data age check.

**Should the stop switch close open positions?**
Not by default. The switch stops and cancels. A person decides the rest.

**Can a venue cancel my orders if my bot disconnects?**
Some offer it. Betfair and Polymarket say cancellation is not guaranteed.

Last reviewed: December 24, 2026. Details about Betfair Exchange, Kalshi and Polymarket come from their public websites (the source links above) and may change. Betfair, Kalshi and Polymarket are trademarks of their owners. TerminalUp does not operate any of these venues. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
