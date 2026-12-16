path: /trading-api/pinny-api-alternative
title: A Pinny API alternative
meta_title: Pinny API Alternative: Pinny Prices From Code | TerminalUp
meta_description: Pinny closed its API to the general public in July 2025. The TerminalUp Trading API puts Pinny prices back in reach of your code, from one account. By application.

# A Pinny API alternative

**Pinny closed its API to the general public on July 23, 2025. Traders who placed bets through it from code lost that route. The TerminalUp Trading API is a way back in. Pinny prices are in the TerminalUp order book, next to betting exchanges and prediction markets, and your code takes them from one TerminalUp account. Access is private and by application.**

[Apply for API access](/trading-api/apply)

## What closed

The Pinny API let a program bet every bet type on every sport. Since July 23, 2025 its own documentation says access is closed for the general public and handled on request.

Two things went with it for most users:

1. **Prices from code.** The reference line many models were tested against.
2. **Orders from code.** Programmatic bet placement at a low-margin, high-limit book.

Odds feeds that re-serve Pinny prices have appeared since. They cover the first item. The ones we reviewed are data only and do not place a bet.

## What the Trading API gives back

- **Pinny prices in the book.** They sit in the same order book as every other venue, with venue fees already inside.
- **Orders from code.** Side, size and price in one request. Fills and positions come back as data.
- **No Pinny account.** You fund one TerminalUp account. Orders route to venues from it.
- **More than Pinny.** When an exchange or a prediction market shows a better price than Pinny, your code sees it in the same book and can take that one.
- **One position report.** Every fill from every venue in one place.

## Proof

One automated trading system on the API has filled more than 1,500 orders at Pinny, as of December 16, 2026. In play, Pinny is often the best price on the board, which is why traders want it back.

That figure describes one system's order flow. It is not a forecast and not a promise that any order fills.

## The routes compared

| Route | Pinny prices | Orders at Pinny from code | Other venues | Notes |
| --- | --- | --- | --- | --- |
| Ask Pinny for API access | Yes | Yes | No | Decided by Pinny, case by case |
| A Pinny odds feed | Yes | No | No | Data only |
| TerminalUp Trading API | Yes | Yes | Yes | Private, by application |

## Before you switch a bot over

If your program placed bets through the Pinny API, the replacement has to do the same five jobs.

- **Orders from code.** Not a screen and not an alert.
- **Low cost.** Thin margins were the point. Compare the price you get after every fee.
- **Size.** Limits that fit your stakes, and more than one venue to split across.
- **Stable ids and a stream.** So the bot you already wrote needs a new adapter, not a rewrite.
- **A position report.** One place to reconcile.

The Trading API covers all five. More on the first steps: [How to place bets with an API](/trading-api/place-bets-with-an-api).

## Access

The Trading API is private. Access is by application, and the highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**Is the Pinny API still available?**
Not to the general public. Its documentation says access has been closed for the general public since July 23, 2025.

**Can I place bets at Pinny prices through an API?**
Yes, through the TerminalUp Trading API, once you are approved. Pinny prices are in the TerminalUp order book and your code can take them.

**Do I need a Pinny account?**
No. You fund one TerminalUp account. Orders route to venues from it.

**Can I still get Pinny odds through an API?**
Third-party feeds re-serve Pinny prices. The ones we reviewed are data only and do not place bets. The TerminalUp order book carries Pinny prices and lets you act on them.

**What does it cost?**
0.5% commission on trades. Venue fees are already inside the prices. There is no subscription.

**Who can use the TerminalUp Trading API?**
It is private and by application. High-volume traders, teams and syndicates go first.

Last reviewed: December 16, 2026. Pinny is the name traders use for a well-known sharp sportsbook. Which venues are available to you depends on the market and on your eligibility, which is confirmed during onboarding. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
