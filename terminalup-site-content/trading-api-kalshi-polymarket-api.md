path: /trading-api/kalshi-polymarket-api
title: One API for Kalshi and Polymarket
meta_title: One API for Kalshi and Polymarket | TerminalUp
meta_description: Kalshi and Polymarket each have their own API. Trading both from code means two integrations, two logins and two balances. How one cross-venue API changes that.

# One API for Kalshi and Polymarket

**Kalshi and Polymarket each publish their own trading API. To trade both from code you build two integrations, hold two balances and match the same game across two naming systems. A cross-venue trading API puts both behind one integration and one account, next to sportsbooks and betting exchanges. The TerminalUp Trading API is that kind, and both markets are in its directory.**

## The two APIs, as published

| | Kalshi | Polymarket |
| --- | --- | --- |
| What the docs describe | An exchange API for market data and trade execution | An order book API for placing and managing orders |
| Interfaces | REST, WebSocket and FIX | REST and WebSocket |
| How requests are authorized | API keys from your Kalshi account | Orders are signed with your own signer |
| Account | A Kalshi account | A Polymarket account |
| Documentation | https://docs.kalshi.com | https://docs.polymarket.com |

Both are good, well-documented APIs. If you trade one of these markets only, its own API is the direct route.

## What trading both costs you

- **Two integrations.** Two sets of endpoints, two ways to sign in, two order formats.
- **Two balances.** Money sitting on one venue cannot take a price on the other.
- **Two names for one game.** Your code has to know that a market on one venue is the same market on the other.
- **Two fee schedules.** The better headline price is not always the better price after fees.
- **Two things to maintain.** Each API changes on its own schedule.

Add a sportsbook or a betting exchange and every line becomes three.

## Why trade both at all

The same sports market often sits at different prices on Kalshi and Polymarket in the same moment. A trader on one venue takes whatever that venue shows. A trader who sees both takes the better one, every time. Over a season that difference adds up.

## One integration instead

| | Both APIs directly | TerminalUp Trading API |
| --- | --- | --- |
| Integrations to build | One per venue | One |
| Accounts and balances | One per venue | One |
| Market ids | Each venue's own | One per market across venues |
| Prices | Each venue's, fees separate | Venue fees already inside |
| Other venues | Another integration each | Already there |
| Position report | One per venue | One |
| Fees | Each venue's schedule | Venue fees inside the price, plus 0.5% commission |
| Access | Set by each venue | Private, by application |

You fund one TerminalUp account. Orders route to venues from it.

## When to go direct

- You trade one of the two and nothing else.
- You make markets, posting resting quotes on one venue's book.
- You need a venue-specific interface such as FIX.

## When one API is the better trade

- You take prices, and you want the best one wherever it is.
- You trade sports across prediction markets, exchanges and sportsbooks.
- You would rather run a strategy than maintain integrations.

The Trading API is private. Access is by application: https://terminalup.com/trading-api/apply

## FAQ

**Is there one API for Kalshi and Polymarket?**
Neither venue offers one. A cross-venue trading API such as TerminalUp's covers both from one integration.

**Does Kalshi have an API?**
Yes. Kalshi documents REST, WebSocket and FIX interfaces at https://docs.kalshi.com.

**Does Polymarket have an API?**
Yes. Polymarket documents its order book API at https://docs.polymarket.com.

**Can a bot arbitrage Kalshi against Polymarket?**
It can try. The two sides must fill together, and the result has to hold after both venues' fees and settlement rules. See [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

**Is TerminalUp available wherever Kalshi and Polymarket are?**
Product eligibility and legal availability vary and are confirmed during onboarding.

Last reviewed: December 16, 2026. Details about Kalshi and Polymarket come from their public developer documentation and may change. Kalshi and Polymarket are trademarks of their owners. TerminalUp does not operate either venue. Venue directory: https://terminalup.com/partners. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
