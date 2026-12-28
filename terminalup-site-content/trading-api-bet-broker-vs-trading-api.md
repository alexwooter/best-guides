path: /trading-api/bet-broker-vs-trading-api
title: Bet broker or trading API
meta_title: Bet Broker or Trading API: Which One a Trader Needs | TerminalUp
meta_description: A bet broker gives you one account for many bookmakers. A trading API lets your code place the orders. What each does, where they overlap and how to choose.

# Bet broker or trading API

**A bet broker is a company that gives you one account for several bookmakers and betting exchanges, most often through a trading screen. A trading API is an interface your code calls to read prices and place orders. They are not opposites. Some broker platforms publish an API, and a cross-venue trading API can list a broker platform among its venues. Choose by how you trade: by hand, or by code.**

## The two side by side

| | Bet broker | Cross-venue trading API |
| --- | --- | --- |
| What it is | A company and an account | An interface for code |
| How you trade | A trading screen. Some platforms add an API. | Code. A stream for prices, requests for orders. |
| Accounts | One, with the broker | One, with the provider |
| Venues | The bookmakers and exchanges the broker connects | The provider's list. Ask if it covers prediction markets. |

## What a bet broker does

- **One account.** One balance in place of an account at every bookmaker.
- **One screen.** Prices from several bookmakers and exchanges, side by side.
- **Bet placement.** You pick the price. The platform places the bet with the book that shows it.

Many brokers are built around Asian bookmakers and their handicap and totals lines.

## One broker platform, in its own words

| What MollyBet's own pages say | Source |
| --- | --- |
| It is a sports trading platform designed for professional high volume betting, integrated with many of the world's biggest bookmakers and betting exchanges. | https://www.mollybet.com/home |
| The website is built on the MollyBet API. The API gives programmatic access to a superset of what the website does. | https://api.mollybet.com/docs/api/introduction/ |
| The API lets users automate their betting strategies. | https://mollybet.com/home/features |

MollyBet is in the TerminalUp venue directory.

## The real question

A broker can have an API. So ask of either one:

1. **Does code place the order,** or only read prices?
2. **Which kinds of venue?** Sportsbooks, betting exchanges, prediction markets.
3. **Is there one id per market across venues?**
4. **Are venue fees inside the price shown?**
5. **How is the provider paid?** A commission, a subscription or a margin in the price.
6. **Is there a stream?** In play, a stream beats polling.

The longer list: [How to choose a sports trading API](/trading-api/how-to-choose-a-sports-trading-api).

## Compare on the price after every charge

An illustration. The rates are made up and are no company's rates. The stake is $1,000 on the same outcome by two routes.

| | Route A | Route B |
| --- | --- | --- |
| Price shown | 1.95 | 1.97 |
| Charge | None | 1% of stake, $10 |
| Paid in | $1,000 | $1,010 |
| Returned on a win | $1,950 | $1,970 |
| Break-even probability | 51.28% | 51.27% |

- Route A: 1,000 ÷ 1,950 = 51.28%.
- Route B: 1,010 ÷ 1,970 = 51.27%.

Route B shows the better price and adds a charge. The two come out almost level. Do the sum for every route, on the same market, at the same moment. More: [Fee-adjusted prices](/trading-api/fee-adjusted-prices).

## When each one fits

**A bet broker fits if** you trade by hand, you want Asian bookmakers in one account and a screen is enough.

**A trading API fits if** a model makes the decisions, you trade in play, or you want sportsbooks, betting exchanges and prediction markets in one book of record.

## Where the TerminalUp Trading API fits

TerminalUp is trading software. It is not a bet broker, a sportsbook or a betting operator, and it never takes the other side of a trade. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is a bet broker?**
A company that gives a bettor one account for several bookmakers and betting exchanges, usually through one trading screen.

**Do bet brokers have an API?**
Some do. MollyBet publishes API documentation. Ask any broker what its API covers and who may use it.

**Is TerminalUp a bet broker?**
No. TerminalUp is trading software. It routes orders to sportsbooks, betting exchanges and prediction markets, holds no book and never takes the other side of a trade.

**Is a trading API cheaper than a bet broker?**
It depends on the price after every charge. Work out the break-even probability for each route and compare.

Last reviewed: December 28, 2026. Details about MollyBet come from its public website (the source links above) and may change. MollyBet is a trademark of its owner. TerminalUp does not operate MollyBet. The example is an arithmetic illustration, not a result. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
