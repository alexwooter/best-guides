path: /trading-api/glossary
title: Sports trading API glossary
meta_title: Sports Trading API Glossary: The Terms in Plain Words | TerminalUp
meta_description: The words a sports trading API uses, in plain language: market, order book, limit price, fill, partial fill, time in force, exposure, settlement.

# Sports trading API glossary

**This glossary defines the words a sports trading API uses, in plain language. Five carry most of the weight. A market is one question with a set of outcomes, an order book is the list of prices on offer with the size behind each, an order is a request to trade at a price, a fill is what was traded, and a position is what you hold once the fills are added up. The other terms describe how those five behave.**

## Markets and prices

| Term | Meaning |
| --- | --- |
| Market | One question about a game, with a fixed set of outcomes. |
| Outcome | One possible answer in a market. Also called a selection. |
| Market id | The identifier code uses for a market, in place of team names. |
| Decimal odds | The return for every $1 staked, stake included. |
| Implied probability | 1 ÷ decimal odds. A price of 2.00 is 50%. |
| Margin | How far the implied probabilities of all outcomes add up past 100%. |

## The order book

| Term | Meaning |
| --- | --- |
| Order book | Every price on offer for an outcome, with the size at each. |
| Level | One price and the total size on offer at it. |
| Top of book | The best price on offer right now. |
| Depth | The size across all the levels. |
| Back and lay | To back is to bet an outcome happens. To lay is to bet it does not. |
| Bid-ask spread | The gap between the best buying price and the best selling price. |
| Suspension | A pause in a market, often after a score. No orders are accepted. |

More: [How to read a sports order book](/trading-api/sports-order-book).

## Orders

| Term | Meaning |
| --- | --- |
| Order | A request to trade: an outcome, a side, a size and a price. |
| Limit price | The worst price the order accepts. |
| Resting order | An order that waits on the book. |
| Maker and taker | The maker's order rests. The taker's order matches against it. |
| Time in force | The instruction for how long an order lives. |
| Immediate or cancel | Fill what is there now and cancel the rest. |
| Client order id | An id your code gives each order, so it can be found after a timeout. |

## Fills and positions

| Term | Meaning |
| --- | --- |
| Fill | The part of an order that traded, with its size and price. |
| Partial fill | An order that filled for less than its size. |
| Average price | The price across an order's fills, weighted by size. |
| Slippage | The gap between the price you saw and the average price you got. |
| Position | What you hold on an outcome once the fills are added up. |
| Exposure | The most you lose on an event if the worst result happens. |
| Settlement | The venue records the result and pays. |

## The connection

REST is request and answer. It is used for orders and account data. WebSocket is a connection that stays open. It is used for live order books.

## One order, in these words

An illustration. The top of book is 2.10 with $400 behind it. The next level is 2.08 with $1,500. Your code sends $1,000 with a limit price of 2.08, immediate or cancel.

- Two fills come back: $400 at 2.10 and $600 at 2.08.
- Average price: (400 × 2.10 + 600 × 2.08) ÷ 1,000 = 2.088.
- Slippage against the top of book: 2.10 - 2.088 = 0.012.
- Position: $1,000 at 2.088. Exposure: $1,000.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is a sports trading API?**
An API that places orders and tracks fills and positions on sports markets. See [What is a sports trading API?](/trading-api/what-is-a-sports-trading-api)

**What is the difference between an order and a fill?**
An order is what you asked for. A fill is what traded. One order can produce several fills, or none.

**Is a bet the same as an order?**
A bet at a sportsbook is accepted or rejected whole. An order on a book can also rest, fill in part or be cancelled.

**What does time in force mean?**
How long an order lives: until it is cancelled, until a set time, or only for the moment it arrives.

Last reviewed: December 26, 2026. The example is an arithmetic illustration, not a result. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
