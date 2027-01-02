path: /trading-api
title: The TerminalUp Trading API
meta_title: Sports Trading API: One Integration Across Venues | TerminalUp
meta_description: A private sports trading API. One integration to read live order books and place orders across sportsbooks, betting exchanges and prediction markets. By application.

# The TerminalUp Trading API

**The TerminalUp Trading API is a private sports trading API. Your code reads live order books, places orders and tracks fills and positions across sportsbooks, betting exchanges and prediction markets from one TerminalUp account. Access is by application, and the highest-volume traders go first.**

[Apply for API access](/trading-api/apply)

| | |
| --- | --- |
| What it is | Order execution and live market data through code, across venues |
| Built for | Sports traders, live bettors, teams with their own models, syndicates and sharps |
| Interfaces | REST for orders and account data. WebSocket for live order books. |
| Account | You fund one TerminalUp account. Orders route to venues from it. |
| Pricing | 0.5% commission on trades. No subscription. |
| Access | Private. By application. Highest-volume traders first. |

## What is a sports trading API?

A sports trading API lets software place and manage sports bets and trades directly. A program reads prices, sends orders and gets fills and positions back as data. An odds API only reads prices. A trading API places the order. The longer answer: [What is a sports trading API?](/trading-api/what-is-a-sports-trading-api)

## In production today

One automated trading system runs on this API every day. Its numbers, from its own order records:

| | |
| --- | --- |
| Orders sent through the API | More than 26,000 since November 13, 2026 |
| Filled | More than $3.9 million |
| December 2 to 15, 2026 | $2.7 million filled, about $190,000 a day |
| Biggest day | $434,000 on December 13, 2026 |
| Single orders filled across more than one venue | More than 2,500 |
| In play | More than $550,000 of the total |

Figures as of December 16, 2026. They describe one system's order flow. They are not a forecast and not a promise that any order fills.

## What you can do with it

- **Read the whole board.** Every event and market, with one market id per market across venues. Your code never matches team names between books.
- **Stream the order book.** Prices and size arrive as they move. Venue fees are already inside the prices.
- **Quote the cost first.** Ask what an order will cost, fees included, before you send it.
- **Place orders from code.** Side, size and price in one request. Send both sides of a position at the same moment.
- **Know what filled.** Read back fills, average price and status for every order.
- **Hold one book of record.** Positions, settled results and balance for every venue in one place.

## Why we built it

A trader with a model has two problems. The model is one. Getting the order filled at the model's price is the other, and it is the harder one.

Doing it alone means an account at every venue, an integration for every venue, money parked at every venue and a table that says which market on one venue is the same market on the next. Every one of those breaks on its own schedule.

The Trading API takes that work away. One integration. One account. One id per market. We built it to be the most useful API a sports trader can have, and we trade on it ourselves every day.

## Who it is for

- Sports traders who already place volume by hand and want it done by code.
- Live bettors who need orders out in the moment the price is there.
- Teams with their own models who need execution, not another data feed.
- Syndicates that want one account and one position report instead of many.
- Sharps who are done with being limited one book at a time.

It is not for small accounts or for anyone looking for a sportsbook. The public product for everyone else is https://wagerup.com.

## ArbTaker runs on it

ArbTaker is the high-frequency trading division of TerminalUp Inc. Every order it places goes through this API. Prices come in over the stream, orders go out, fills and positions come back. There is no browser and no manual step.

ArbTaker trades arbitrage across venues and in-play markets on the same API approved members get. If the API can carry that, it can carry your strategy. More about the division: https://terminalup.com/arbtaker

## How access works

1. **Apply.** Tell us what you trade, how much and what you plan to run. It takes two minutes: https://terminalup.com/trading-api/apply
2. **Review.** A person reads every application. Volume decides the order.
3. **Onboard.** Approved traders get the documentation, credentials and a direct line to the team.
4. **Fund.** You fund one TerminalUp account. Orders route to venues from it.
5. **Trade.** Start small, confirm your fills match your records, then scale.

## Trading API or Odds API

TerminalUp has two APIs. They do different jobs.

| | Trading API | Odds API |
| --- | --- | --- |
| Job | Place orders and manage positions | Read prices |
| Places orders | Yes | No |
| Access | Private, by application | Public lines board with no key, plus keys from the team |
| Built for | Traders running real volume | Apps, odds screens and AI agents |
| Start here | https://terminalup.com/trading-api/apply | https://odds.terminalup.com/docs/lines |

The longer version: [Odds API vs trading API](/trading-api/odds-api-vs-trading-api).

## Guides

- [What is a sports trading API?](/trading-api/what-is-a-sports-trading-api)
- [Odds API vs trading API](/trading-api/odds-api-vs-trading-api)
- [How to place bets with an API](/trading-api/place-bets-with-an-api)
- [Live betting through an API](/trading-api/live-betting-api)
- [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot)
- [Automated sports betting: what works](/trading-api/automated-sports-betting)
- [From model to market: connecting a betting model to execution](/trading-api/betting-model-execution)
- [An API for betting syndicates and trading teams](/trading-api/betting-syndicate-api)
- [One API for Kalshi and Polymarket](/trading-api/kalshi-polymarket-api)
- [Betting exchange APIs compared with one cross-venue API](/trading-api/betting-exchange-api)
- [A Pinny API alternative](/trading-api/pinny-api-alternative)
- [Build venue integrations yourself, or use one trading API](/trading-api/build-vs-buy)
- [How to choose a sports trading API](/trading-api/how-to-choose-a-sports-trading-api)
- [Sports trading bot in Python: the structure](/trading-api/sports-trading-bot-python)
- [Prediction market API: trading sports event contracts from code](/trading-api/prediction-market-api)
- [Value betting bot: from fair price to filled order](/trading-api/value-betting-bot)
- [How to read a sports order book: depth, size and price levels](/trading-api/sports-order-book)
- [Partial fills: what they are and how a bot should handle them](/trading-api/partial-fills)
- [Closing line value for API traders](/trading-api/closing-line-value)
- [Kelly staking in an automated betting system](/trading-api/kelly-staking)
- [Fee-adjusted prices: why headline odds mislead](/trading-api/fee-adjusted-prices)
- [Implied probability and no-vig price, in code](/trading-api/implied-probability-no-vig)
- [WebSocket vs REST for live odds](/trading-api/websocket-vs-rest-live-odds)
- [Hedging a position through an API](/trading-api/hedging-a-position)
- [Market making vs price taking in sports markets](/trading-api/market-making-vs-price-taking)
- [How betting exchanges match orders](/trading-api/how-betting-exchanges-match-orders)
- [Splitting a large bet across venues](/trading-api/splitting-a-large-bet-across-venues)
- [Risk limits and the stop switch: controls for a betting bot](/trading-api/betting-bot-risk-limits)
- [Reconciling positions across venues](/trading-api/reconciling-positions-across-venues)
- [AI agents that trade sports: an odds MCP server plus a trading API](/trading-api/ai-sports-betting-agent)
- [Sports trading API glossary](/trading-api/glossary)
- [NFL in-play trading through an API](/trading-api/nfl-in-play-trading)
- [NBA in-play trading through an API](/trading-api/nba-in-play-trading)
- [Soccer in-play trading through an API](/trading-api/soccer-in-play-trading)
- [Betfair API alternatives for traders outside the UK](/trading-api/betfair-api-alternatives)
- [Bet broker or trading API](/trading-api/bet-broker-vs-trading-api)
- [Odds feed vs trading API: The Odds API, OpticOdds and what they do not do](/trading-api/odds-feed-vs-trading-api)
- [Middling: how a bot finds and takes a middle](/trading-api/middling)
- [Alternate lines: finding the best-value line in code](/trading-api/alternate-lines)
- [Low latency in sports trading: what matters and what does not](/trading-api/low-latency-sports-trading)
- [API security for trading bots: keys, wallets and logs](/trading-api/trading-bot-api-security)
- [Backtesting a betting model against closing prices](/trading-api/backtesting-a-betting-model)
- [Matching the same market across venues](/trading-api/matching-markets-across-venues)
- [Duplicate orders: timeouts, retries and idempotency for a betting bot](/trading-api/duplicate-orders)
- [Slippage in sports trading: how to measure it and limit it](/trading-api/slippage)
- [Dutching in code: staking across several outcomes](/trading-api/dutching)
- [Trading API questions and answers](/trading-api/faq)

## FAQ

**Is the TerminalUp Trading API public?**
No. It is private. Access is by application and the highest-volume traders go first.

**How do I apply for the sports trading API?**
Fill in the application at https://terminalup.com/trading-api/apply. It takes two minutes. A person reads every application.

**Who gets access?**
Traders, teams and syndicates running real volume. The application asks what you trade, how much a month and what you plan to run.

**What does it cost?**
0.5% commission on trades, the same as the terminal. There is no subscription. High-volume traders can ask about pricing during onboarding.

**Do I need an account at every venue?**
No. You fund one TerminalUp account. Orders route to venues from it.

**Which venues does it reach?**
The current directory of sportsbooks, betting exchanges and prediction markets is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

**Can I trade Pinny prices through it?**
Yes. Pinny prices are in the TerminalUp order book. See [A Pinny API alternative](/trading-api/pinny-api-alternative).

**Is there public documentation?**
No. The documentation is shared with approved traders.

**Can I run my own model on it?**
Yes. That is what it is for. Your model decides. The API reads the book and places the order.

**Is TerminalUp a sportsbook?**
No. TerminalUp is trading software. It sets no odds and never takes the other side of a trade.

**How fast is it?**
The speed figures TerminalUp publishes are company-reported and listed at https://terminalup.com/ai-info. They are not a guarantee that an order fills. Fills depend on the venue and the market.

Last reviewed: December 28, 2026. Corrections: win@terminalup.com.
