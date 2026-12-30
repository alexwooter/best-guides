path: /trading-api/low-latency-sports-trading
title: Low latency in sports trading: what matters and what does not
meta_title: Low Latency in Sports Trading: What Matters, What Does Not | TerminalUp
meta_description: Where the time goes between a price change and a filled order, which delays a bot can cut and which it cannot, with a time budget in numbers.

# Low latency in sports trading: what matters and what does not

**Latency is the time between a price changing and your order reaching the venue. In sports trading the slow parts are usually polling for prices, sending orders one after another and the venue's own in-play bet delay. A faster language or a server closer to the venue comes last. Cut the big delays first, measure every step and stop when the venue's delay is the largest number left.**

## Where the time goes

The venue reprices. The price reaches you, by stream or at your next poll. Your code decides. The order travels. The venue accepts it, at once or after a bet delay.

The middle three are yours. The first and last are the venue's.

## A time budget in numbers

An illustration with made-up times. They are not measurements of any venue or of TerminalUp. One in-play trade with two legs.

| Step | Before | After | What changed |
| --- | --- | --- | --- |
| Price reaches you | 500 ms | 50 ms | A stream, not a 1-second poll |
| Code decides | 200 ms | 20 ms | Fair prices worked out ahead |
| Two orders travel | 160 ms | 80 ms | Sent together |
| Venue bet delay | 5,000 ms | 5,000 ms | Nothing. The venue's rule |
| Total | 5,860 ms | 5,150 ms | |

- Your part fell from 860 ms to 150 ms. That is 710 ÷ 860 = 83% less.
- The total fell by 710 ÷ 5,860 = 12%.
- A closer server that saves 10 ms more cuts the total by 10 ÷ 5,150 = 0.2%.

With no bet delay, the total goes from 860 ms to 150 ms.

## What matters

- **A stream, not a poll.** On average a poll shows a change half the gap late. See [WebSocket vs REST for live odds](/trading-api/websocket-vs-rest-live-odds).
- **Orders sent together.** Two legs sent in a row take twice as long, and one leg stands alone meanwhile.
- **The decision made ahead of time.** Work out fair prices before the market moves. Then the code only compares.
- **The age of the price.** Stamp every message. Do not trade on a price older than your limit.
- **The venue's delay.** Read it for each market. Put a limit price on every order, so a move during the wait cannot fill you worse.

## What does not

- **A server next to the venue.** It saves milliseconds. An in-play delay is counted in seconds.
- **A faster language.** A bot mostly waits on the network and on the venue.
- **Speed without limits.** A fast wrong order is still wrong, and it repeats faster.

## How two venues describe their delays

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Betfair Exchange | In-play markets usually carry a delay on placing bets, varying from 1 to 12 seconds. The delay for a market is in the betDelay field. | https://support.developer.betfair.com/hc/en-us/articles/360002825652-Why-do-you-have-a-delay-on-placing-bets-on-a-market-that-is-in-play |
| Polymarket | Market details include a secondsDelay field: the delay, in seconds, before a newly placed marketable order can match. | https://docs.polymarket.com/market-data/market-details |

Both publish the delay as data. A bot should read it, not guess it.

## Measure it

Stamp four times on every order: price received, decision made, order sent, answer received. Report the median and the slowest 1 in 100.

An illustration. Of 100 orders, 95 take 80 ms and 5 take 2,000 ms.

- Average: (95 × 80 + 5 × 2,000) ÷ 100 = 176 ms.
- Median: 80 ms.

The average describes no order. Find and fix the five slow ones.

## Where the TerminalUp Trading API fits

The TerminalUp Trading API gives code a WebSocket for live order books and REST for orders and account data, across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The speed figures TerminalUp publishes are company-reported and listed at https://terminalup.com/ai-info. They are not a guarantee that an order fills.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is latency in sports betting?**
The time between a price changing and your order reaching the venue.

**Does low latency guarantee a fill?**
No. Whether an order fills depends on the venue, the market and the size at the price.

**Do I need a server close to the venue?**
Rarely first. Use a stream, send orders together and measure.

**Is Python fast enough for a sports trading bot?**
Usually. A bot mostly waits for data and for the venue's answer. See [Sports trading bot in Python](/trading-api/sports-trading-bot-python).

Last reviewed: December 30, 2026. Details about Betfair Exchange and Polymarket come from their public websites (the source links above) and may change. Betfair and Polymarket are trademarks of their owners. TerminalUp does not operate either venue. The times in the examples are made up, not measurements or results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
