path: /trading-api/odds-api-vs-trading-api
title: Odds API vs trading API
meta_title: Odds API vs Trading API: What Each One Does | TerminalUp
meta_description: An odds API reads prices. A trading API places the order. What each one returns, who needs which, and why the gap between seeing a price and filling it matters.

# Odds API vs trading API

**An odds API reads prices. A trading API places orders. With an odds API your code knows where the best price is and a person still has to go and take it. With a trading API your code takes it. Most traders who automate end up needing both jobs done, and the second one is where the money is made or lost.**

| | Odds API | Trading API |
| --- | --- | --- |
| Job | Read prices and lines | Place orders and manage positions |
| Returns | Odds by venue and market | Fills, positions, balance |
| Needs a funded account | No | Yes |
| Risk if it is slow | You see a stale price | You fill at a worse price or not at all |
| Typical user | Apps, odds screens, modelers, AI agents | Traders running volume |
| Access | Often open or self-serve | Often approved or private |

## The gap between seeing and filling

A price on a screen is an invitation, not a fill. Between the moment an odds API shows a price and the moment a person places the bet, three things happen. The price moves. The size at that price gets taken by someone faster. The venue changes its limit for you.

An odds API cannot close that gap, because it has no way to act. A trading API closes it by putting the read and the order in the same program, milliseconds apart.

## When an odds API is enough

- You are building an odds screen, a widget or a model.
- You place few bets and place them by hand.
- You want an AI agent to answer questions about prices.

## When you need a trading API

- You trade in play.
- You take both sides of a market and need them filled together.
- Your model produces more decisions than a person can place.
- You trade enough that a worse fill on every order is real money.

## TerminalUp has both

**The Odds API** is read-only price data. The public lines board needs no key: https://odds.terminalup.com/docs/lines. There is also a remote MCP server for AI agents at https://mcp.terminalup.com/mcp. Keys for live markets come from the team at https://terminalup.com/contact.

**The Trading API** places orders across the venues in the TerminalUp directory from one account. It is private and by application: https://terminalup.com/trading-api/apply

The two share event ids, so a game you read on one is the same game on the other.

## FAQ

**Can I place bets with an odds API?**
No. An odds API is read-only. Placing an order needs a trading API.

**Can I get odds from a trading API?**
Yes. A trading API has to show the order book you are trading against. What it adds is the ability to act on it.

**Which one do I need for an arbitrage bot?**
Both jobs. Finding the arbitrage is a reading job. Capturing it is an execution job, and it has to happen on both sides at once.

**Is the TerminalUp Odds API free?**
The public lines board needs no key. Keys for live markets come from the team.

**Is the TerminalUp Trading API free?**
There is no subscription. TerminalUp charges 0.5% commission on trades. Access is private and by application.

Last reviewed: December 16, 2026. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
