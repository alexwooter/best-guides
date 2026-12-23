path: /trading-api/market-making-vs-price-taking
title: Market making vs price taking in sports markets
meta_title: Market Making vs Price Taking in Sports Markets | TerminalUp
meta_description: A market maker posts prices and waits. A price taker trades against prices already on the book. What each earns and risks, with worked numbers.

# Market making vs price taking in sports markets

**A market maker posts prices on the book and waits for someone to trade against them. A price taker trades against prices that are already there. The maker gets a better price and no promise of a fill. The taker gets the fill now and pays the spread for it.**

## The two side by side

| | Market maker | Price taker |
| --- | --- | --- |
| Sends | Orders that rest on the book | Orders that match right away |
| Price | Its own, if someone takes it | The price on the book |
| Earns | The spread | The gap between its fair price and the book |
| Main risk | A fill just before the price moves against it | The price is gone before the order lands |

## The spread in numbers

An illustration. A contract pays $1 if the home team wins. The best bid is 48 cents and the best ask is 51 cents. Your model says 54%.

- **Take.** Buy at 51 cents now. Expected value: 0.54 - 0.51 = 3 cents a contract, or $30 on 1,000 contracts.
- **Make.** Bid 49 cents and wait. If it fills: 0.54 - 0.49 = 5 cents a contract, or $50 on 1,000 contracts.

The extra 2 cents come with a condition. Someone has to sell at 49. If nobody does, the maker has no position.

## Quoting both sides

A maker with no view quotes around a fair price. Say fair is 50 cents. It bids 49 and asks 51, for 1,000 contracts each.

- **Both fill.** 2 cents × 1,000 = $20 whichever team wins, before fees.
- **Only the bid fills, then fair drops to 46.** 3 cents × 1,000 = $30 down.

One bad fill costs more than one good round trip earns.

## Why a maker's fills lean bad

A resting order is an offer anyone can take at any moment. The traders quickest to take it know something the maker has not priced yet: a goal, an injury, a sharper price on another venue. This is called adverse selection.

So a maker's code does three things:

- **Reprices on every move.** A late quote is the first one taken.
- **Cancels fast.** When the feed goes quiet, pull every quote.
- **Caps inventory.** A position limit for each outcome and event.

A taker's risk is the mirror of this. See [Partial fills](/trading-api/partial-fills).

## What three venues give a maker

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Betfair Exchange | In-play markets usually carry a bet delay. On some of them, orders that will not match right away skip it. Betfair calls these passive orders. | https://support.developer.betfair.com/hc/en-us/articles/360002825652-Why-do-you-have-a-delay-on-placing-bets-on-a-market-that-is-in-play and https://support.developer.betfair.com/hc/en-us/articles/26791968420636-How-can-I-identify-markets-that-accept-passive-orders-via-the-Betfair-API |
| Kalshi | Queue position is set by price-time priority. Self-trade prevention has two settings: one cancels the incoming order, the other cancels the resting order and keeps matching. | https://docs.kalshi.com/api-reference/orders/get-order-queue-position and https://docs.kalshi.com/api-reference/orders/create-order-v2 |
| Polymarket | A post-only order that would match at once is rejected. Orders cannot be edited in place, so changing a quote means cancelling it and sending a new one. | https://docs.polymarket.com/trading/orders/create and https://docs.polymarket.com/developers/market-makers/trading |

How a queue works: [How betting exchanges match orders](/trading-api/how-betting-exchanges-match-orders).

## Which one are you

- **Your model says a price is wrong.** You are a taker. Your edge has to be bigger than the spread and the fees.
- **You want to earn the spread on one book.** You are a maker. You need that venue's own API, its queue rules and its fee terms.

## Where the TerminalUp Trading API fits

The TerminalUp Trading API suits a trader who takes prices and wants the best one wherever it sits. Code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

To rest quotes on one venue's book, use that venue's own API.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is a market maker in sports betting?**
A trader who posts prices on an exchange or a prediction market and waits for others to trade against them.

**What is a price taker?**
A trader who accepts a price already on offer, on an order book or on a sportsbook's screen.

**Is market making better than price taking?**
Neither by nature. A maker earns the spread and risks bad fills. A taker pays the spread and needs an edge larger than it.

**Do makers pay lower fees than takers?**
On some venues. Fee terms differ by venue and by market. Read each venue's own fee page.

Last reviewed: December 23, 2026. Details about Betfair Exchange, Kalshi and Polymarket come from their public websites (the source links above) and may change. Betfair, Kalshi and Polymarket are trademarks of their owners. TerminalUp does not operate any of these venues. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
