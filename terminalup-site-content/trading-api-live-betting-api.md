path: /trading-api/live-betting-api
title: Live betting through an API
meta_title: Live Betting API: How In-Play Trading From Code Works | TerminalUp
meta_description: In-play prices last seconds. What a live betting API must provide, how to design orders for markets that move and suspend, and where one cross-venue API fits.

# Live betting through an API

**A live betting API lets a program place in-play orders while the game is on. It matters because an in-play price can be gone in seconds, sooner than a person can read it, decide and click. To trade live from code you need a price stream, orders that carry their own price, and a firm rule for what happens when an order is late.**

## What is different in play

| | Pre-game | In play |
| --- | --- | --- |
| How long a price lasts | Minutes to hours | Seconds |
| Market status | Open | Opens, suspends and reopens around every big play |
| Size at the best price | Deeper | Thinner, and it refills |
| Venue handling | Accepts or rejects at once | Many venues hold a live order briefly before accepting it |
| What a slow order costs | A slightly worse price | A miss, or a fill after the edge is gone |

## What the API has to give you

- **A stream.** Order books pushed to you as they change. Asking once a second is too slow.
- **A price on every order.** The order says the worst price you will take. If the market has moved past it, you want no fill, not a bad one.
- **Fast, clear answers.** Filled, part filled or not filled, with the size and the average price.
- **Room to send orders together.** Several small orders at once, across venues, instead of one large order waiting in a line.
- **Market status.** Your program has to know a market is suspended before it sends, not after.

## Rules that hold up

1. **Decide the price limit before the game.** How far past the quoted price will you go? Set it per sport and stick to it.
2. **Send smaller, send more.** Thin books punish one large order. Several small ones fill closer to the quote.
3. **Put a clock on every order.** If there is no answer inside your time limit, stop and look the order up. Do not send it again blind.
4. **Never assume.** Read the fill. A late answer is not a no.
5. **Know your exit before you enter.** If one side of a two-sided trade fills and the other does not, the rule for what happens next is written down in advance.
6. **Keep one switch.** In-play mistakes repeat fast. One control stops everything.

## Where the edge is

Live markets are where prices disagree most. Venues update at different speeds after a score, a turnover or an injury. For a few seconds the same market sits at two prices. A trader with a stream and an API can act inside that window. A trader with a browser cannot.

## Live trading on TerminalUp

The TerminalUp Trading API streams live order books and takes orders across the venues in the TerminalUp directory from one account. ArbTaker, the high-frequency trading division of TerminalUp Inc., trades in-play markets through it every day.

The API is private. Access is by application, and the highest-volume traders go first: https://terminalup.com/trading-api/apply

Speed figures TerminalUp publishes are company-reported. They are not a guarantee that an order fills. In play, the venue and the market decide.

## FAQ

**Can you bet live through an API?**
Yes, with a trading API that covers in-play markets and a funded account. You also need a price stream, because polling is too slow.

**Why do live bets get rejected?**
The price moved, the market suspended, or the size at that price was taken before the order arrived.

**What is a bet delay?**
A short hold some venues place on in-play orders before accepting them. The venue uses it to check the price is still fair after the latest play.

**Is live trading riskier than pre-game?**
The prices move faster and the books are thinner, so mistakes cost more and repeat faster. That is why limits and a stop switch come first.

**Does the TerminalUp Trading API cover in-play markets?**
Yes. Coverage follows the venues in the directory at https://terminalup.com/partners.

Last reviewed: December 16, 2026. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
