path: /trading-api/websocket-vs-rest-live-odds
title: WebSocket vs REST for live odds
meta_title: WebSocket vs REST for Live Odds: What a Trading Bot Needs | TerminalUp
meta_description: REST answers when you ask. A WebSocket pushes each price change as it happens. Which to use for live odds, orders and fills, with worked numbers.

# WebSocket vs REST for live odds

**REST answers when your code asks. A WebSocket stays open and pushes every change as it happens. For live odds, use the WebSocket: polling REST shows prices that are already old and spends most requests on nothing new. Keep REST for placing orders and reading account data, because a trading bot needs both.**

## The two side by side

| | REST | WebSocket |
| --- | --- | --- |
| How data arrives | Your code asks, the server answers | The server pushes each change |
| Age of a price | Up to the gap between polls | The time one message takes to arrive |
| What you must handle | Request limits and retries | Dropped connections and missed messages |

## What polling costs

These are illustrations. A bot watches 200 markets.

| Gap between polls | Requests a minute | Average age of a change | Worst case |
| --- | --- | --- | --- |
| 1 second | 200 × 60 = 12,000 | 0.5 seconds | 1 second |
| 5 seconds | 200 × 12 = 2,400 | 2.5 seconds | 5 seconds |

On average a change waits half the gap, plus the request time.

Most requests bring nothing. Say a market moves 6 times in a minute and the bot polls it every second. 60 requests, 6 changes. 54 ÷ 60 = 90% of the answers repeat the one before.

Polling faster does not fix it. Venues limit requests, and in play a price can be gone in seconds. See [Live betting through an API](/trading-api/live-betting-api).

## How a stream works

1. **Connect and subscribe** to the markets you want.
2. **Take the snapshot.** The full book for each market arrives first.
3. **Apply each update in order.** Every message changes your local copy of the book.
4. **Check the sequence.** Where the venue numbers its messages, a gap means one was missed.
5. **Start again after a gap.** Drop the local book and take a new snapshot.

Your bot trades on that local copy. See [How to read a sports order book](/trading-api/sports-order-book).

## How three venues describe their streams

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Kalshi | The order book channel sends a full snapshot first, then incremental updates, applied in sequence order. A gap is recovered with a new snapshot or a new subscription. | https://docs.kalshi.com/websockets/orderbook-updates and https://docs.kalshi.com/changelog |
| Polymarket | A public market channel sends book, price_change, last_trade_price and tick_size_change messages. A separate authenticated channel sends the user's own order and trade updates. | https://docs.polymarket.com/api-reference/wss/market and https://docs.polymarket.com/api-reference/wss/user |
| Betfair Exchange | On subscribing to the market stream you are sent an initial image of the market, then updates for a market cache. The stated benefit is not having to poll constantly. | https://support.developer.betfair.com/hc/en-us/articles/360000402291-Market-Order-Stream-API-How-does-it-work |

## What a stream asks of your code

- **A dead connection looks like a quiet market.** Put a clock on the stream. If nothing arrives inside your limit, stop sending orders.
- **A slow reader trades on old prices.** Stamp each message and measure its age.

## Which one for which job

| Job | Use | Why |
| --- | --- | --- |
| Live order book | WebSocket | Prices move faster than you can ask |
| Placing an order | REST | One request, one clear answer |
| Balance and positions | REST | They change only on a fill, a settlement or a transfer |

## Where the TerminalUp Trading API fits

The TerminalUp Trading API splits the work the same way: WebSocket for live order books, REST for orders and account data. Code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One integration, not a stream format for every venue.
- One market id per market across venues.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

A stream shows a price sooner. It is not a guarantee that an order fills.

## FAQ

**Is WebSocket faster than REST for live odds?**
Yes, for prices that change often. A WebSocket pushes each change as it happens. REST shows it at your next request.

**Can I trade in play with REST polling alone?**
You can, and you will act on old prices. Before the game, polling can be enough.

**Do I still need REST if I have a WebSocket?**
Yes. Orders and account data usually go over REST.

**What should a bot do when the WebSocket disconnects?**
Stop sending orders on the old book. Reconnect, take a new snapshot, then resume.

Last reviewed: December 22, 2026. Details about Kalshi, Polymarket and Betfair Exchange come from their public websites (the source links above) and may change. Kalshi, Polymarket and Betfair are trademarks of their owners. TerminalUp does not operate any of these venues. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
