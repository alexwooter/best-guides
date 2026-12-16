path: /trading-api/betting-exchange-api
title: Betting exchange APIs compared with one cross-venue API
meta_title: Betting Exchange API: Venue APIs vs One Cross-Venue API | TerminalUp
meta_description: Betting exchanges and prediction markets publish APIs for placing orders. What they share, where they differ, and when one cross-venue trading API is the better build.

# Betting exchange APIs compared with one cross-venue API

**A betting exchange API lets your code place orders on that exchange's order book. Several exchanges and prediction markets publish one, including Betfair Exchange, Kalshi, Polymarket and SX Bet. Each covers its own venue only. A cross-venue trading API covers many venues from one integration and one account. Which one you want depends on whether you trade one book or the best price across all of them.**

## What exchange APIs have in common

An exchange matches users against each other and has no house position, so it has less reason to keep a program out. That is why trading APIs are common on exchanges and rare at retail sportsbooks. Most exchange APIs give you:

- A list of events and markets.
- The order book, with size at each price.
- Order placement and cancellation.
- Your open orders, matched bets and balance.
- A stream for live updates.

## A few that publish documentation

| Venue | Kind | What its documentation describes | Docs |
| --- | --- | --- | --- |
| Betfair Exchange | Betting exchange | Betting and account APIs plus a stream API. An application key is required, with a delayed key for development and a live key by application. | https://developer.betfair.com |
| Kalshi | Prediction market | REST, WebSocket and FIX for market data and trade execution | https://docs.kalshi.com |
| Polymarket | Prediction market | An order book API for placing and managing orders | https://docs.polymarket.com |
| SX Bet | On-chain betting exchange | An API and a JavaScript library for posting and filling orders | https://github.com/sportx-bet/sportx-js |

All four are in the TerminalUp venue directory.

## Where they differ

Everything that matters to your code.

- **Sign-in.** Application keys, signed requests, wallet signatures. Each venue has its own.
- **Price format.** Decimal odds, cents on the dollar, implied probability.
- **Sides.** Back and lay on one venue. Yes and no on another.
- **Market names and ids.** No two venues name a game the same way.
- **Fees.** Commission on winnings at one, per-contract fees at another.
- **Settlement rules.** Overtime, postponements and voids are handled venue by venue.
- **Access.** Some keys are instant. Some need approval.

One exchange is a week of work. Five exchanges is five different weeks, then five things to keep running.

## One cross-venue API

| | An exchange's own API | A cross-venue trading API |
| --- | --- | --- |
| Venues covered | One | Many |
| Accounts and balances | One per venue | One |
| Market ids | The venue's own | One per market across venues |
| Price format | The venue's own | One format, fees inside |
| Posting resting quotes | Yes | Use the venue's own API for that |
| Taking the best price anywhere | Only on that venue | Yes |
| Maintenance | Yours, per venue | The provider's |

The TerminalUp Trading API is the cross-venue kind. It reads live order books and places orders across the sportsbooks, betting exchanges and prediction markets in its directory. You fund one TerminalUp account. Orders route to venues from it.

## Which to choose

**Use an exchange's own API if** you make markets on that exchange, you trade that exchange only, or you need a feature only it has.

**Use a cross-venue API if** you take prices and want the best one wherever it sits, you trade the same markets on several venues, or you do not want capital split across accounts.

The TerminalUp Trading API is private and by application. The highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**What is a betting exchange API?**
An interface that lets software read an exchange's order book and place, cancel and track orders on it.

**Which betting exchanges have an API?**
Betfair Exchange, Kalshi, Polymarket and SX Bet all publish developer documentation for placing orders. Check each venue's site for current access rules.

**Is the Betfair API free?**
Betfair's developer documentation sets out the terms for delayed and live application keys. Check it for current terms: https://developer.betfair.com

**Can one API trade several exchanges?**
Not an exchange's own API. A cross-venue trading API can.

**Do I lose anything by using a cross-venue API?**
Venue-specific features, and the ability to rest quotes on one venue's book. For that, go direct.

Last reviewed: December 16, 2026. Details about Betfair Exchange, Kalshi, Polymarket and SX Bet come from their public developer documentation and may change. Those names are trademarks of their owners. TerminalUp does not operate any of these venues. Venue directory: https://terminalup.com/partners. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
