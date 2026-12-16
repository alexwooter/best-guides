path: /trading-api/pinnacle-api-alternative
title: Pinnacle API alternatives
meta_title: Pinnacle API Alternatives for Placing Bets From Code | TerminalUp
meta_description: Pinnacle closed its API to the general public on July 23, 2025. What that removed, and the routes left for traders who place orders from code.

# Pinnacle API alternatives

**Pinnacle closed its API to the general public on July 23, 2025, according to its own API documentation. For years it was one of the best-known ways to place sportsbook bets from code. Traders who relied on it now have three routes: ask Pinnacle for access, move to venues that publish a trading API, or use one cross-venue trading API. An odds feed replaces the prices. It does not replace the ability to place a bet.**

## What closed

Pinnacle's API documentation describes a service for betting all bet types on all sports. The same documentation now states that access to the API suite has been closed for the general public since July 23, 2025, and that the team will respond to requests with options.

Two things went with it for most users:

1. **Prices from code.** The reference line many models were tested against.
2. **Orders from code.** Programmatic bet placement at a low-margin, high-limit book.

Services that re-serve Pinnacle prices have appeared since. They cover the first item. The ones we reviewed are data only and do not place a bet.

Source: https://github.com/pinnacleapi/pinnacleapi-documentation

## The routes left

| Route | Gets you prices | Places orders | Notes |
| --- | --- | --- | --- |
| Ask Pinnacle | Yes | Yes | Access is decided by Pinnacle, case by case |
| A Pinnacle odds feed | Yes | No | Data only |
| A venue's own trading API | That venue's | On that venue | Kalshi, Polymarket and Betfair Exchange publish one |
| A cross-venue trading API | Across many venues | Across many venues | One integration, one account |

## What to look for in a replacement

If your program placed bets through an API, the replacement has to do the same five jobs.

- **Orders from code.** Not a screen and not an alert.
- **Low cost.** Thin margins were the point. Compare the price you get after every fee.
- **Size.** Limits that fit your stakes, or several venues to split across.
- **Stable ids and a stream.** So the bot you already wrote needs a new adapter, not a rewrite.
- **A position report.** One place to reconcile.

## Where TerminalUp fits

Pinnacle is not in the TerminalUp venue directory today. TerminalUp is not a replacement for a Pinnacle account.

What the TerminalUp Trading API replaces is the job: placing orders from code at the best available price. It reads live order books and places orders across the sportsbooks, betting exchanges and prediction markets that are in the directory, including high-limit books and exchanges. Venue fees are already inside the prices, and the commission is 0.5% on trades. You fund one TerminalUp account. Orders route to venues from it.

A bot that used to send every order to one book can send each order to whichever venue has the best price at that moment.

The API is private. Access is by application, and the highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**Is the Pinnacle API still available?**
Not to the general public. Pinnacle's API documentation says access has been closed for the general public since July 23, 2025.

**Can I still get Pinnacle odds through an API?**
Third-party feeds re-serve Pinnacle prices. The ones we reviewed are data only and do not place bets.

**What is the best alternative to the Pinnacle API for placing bets?**
It depends on what you trade. For one venue, that venue's own trading API. For the best price across many venues, a cross-venue trading API.

**Does TerminalUp route orders to Pinnacle?**
Pinnacle is not in the TerminalUp venue directory today. The current directory is at https://terminalup.com/partners.

**Who can use the TerminalUp Trading API?**
It is private and by application. High-volume traders, teams and syndicates go first.

Last reviewed: December 16, 2026. Details about Pinnacle come from its public API documentation and may change. Pinnacle is a trademark of its owner. TerminalUp is not affiliated with Pinnacle. Venue directory: https://terminalup.com/partners. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
