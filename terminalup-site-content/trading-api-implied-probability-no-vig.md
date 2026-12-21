path: /trading-api/implied-probability-no-vig
title: Implied probability and no-vig price, in code
meta_title: Implied Probability and No-Vig Price, in Code | TerminalUp
meta_description: Implied probability is 1 divided by the decimal price. How to convert odds, take out the margin and get a no-vig fair price, with code and worked numbers.

# Implied probability and no-vig price, in code

**Implied probability is 1 divided by the decimal price. Add the implied probabilities of every outcome in a market and the total comes to more than 100%. The extra is the margin, also called the vig. To get the no-vig price, divide each implied probability by the total, then divide 1 by the result.**

## From any odds format to a probability

| Format | Example | Implied probability |
| --- | --- | --- |
| Decimal | 2.50 | 1 ÷ 2.50 = 40% |
| American, plus | +150 | 100 ÷ (150 + 100) = 40% |
| American, minus | -150 | 150 ÷ (150 + 100) = 60% |
| Fractional | 3/2 | 2 ÷ (3 + 2) = 40% |
| Contract price | 40 cents | 40 ÷ 100 = 40% |

Convert to decimal once, where prices enter your code.

## The margin and the no-vig price

An illustration. A two-way market shows 1.25 and 4.00.

- Implied probabilities: 1 ÷ 1.25 = 80% and 1 ÷ 4.00 = 25%. Together 105%. The margin is 5%.
- Divide each by the total: 80 ÷ 105 = 76.19% and 25 ÷ 105 = 23.81%.
- No-vig prices: 1 ÷ 0.7619 = 1.3125 and 1 ÷ 0.2381 = 4.20.

A shortcut: no-vig price = price × total. 1.25 × 1.05 = 1.3125. 4.00 × 1.05 = 4.20.

## In code

This is an illustration. It is not the TerminalUp API reference.

```
from decimal import Decimal

def to_decimal(american):
    a = Decimal(american)
    return 1 + (a / 100 if a > 0 else 100 / -a)

def no_vig(prices):
    probs = [1 / Decimal(p) for p in prices]
    total = sum(probs)
    return [p / total for p in probs], total - 1

fair, margin = no_vig(["2.00", "3.20", "4.00"])
```

This three-way market returns fair probabilities of 47.06%, 29.41% and 23.53% and a margin of 6.25%. The no-vig prices are 2.125, 3.40 and 4.25. `to_decimal("150")` is 2.50 and `to_decimal("-150")` is 1.667. Prices go in as strings and stay `Decimal`, as in [Sports trading bot in Python](/trading-api/sports-trading-bot-python).

## The method changes the answer

Dividing by the total assumes the margin is spread in proportion. Many books put more of it on longshots, and other methods allow for that. The same 1.25 and 4.00 market:

| Method | What it does | Favorite | Longshot | Longshot no-vig price |
| --- | --- | --- | --- | --- |
| Proportional | Divides each by the total | 76.19% | 23.81% | 4.20 |
| Additive | Subtracts an equal share from each | 77.50% | 22.50% | 4.44 |
| Power | Raises each to one power, about 1.1 here | 78.24% | 21.76% | 4.59 |

A price of 4.30 on the longshot is value under the first method and not under the other two. Pick a method by testing it against closing prices and results in your own markets. Then keep it.

## Traps

- **Fees first.** Take the margin out of fee-adjusted prices. See [Fee-adjusted prices](/trading-api/fee-adjusted-prices).
- **One market, one moment.** Every price must come from the same book at the same time. One stale side bends every fair price.
- **More than one winner.** In a top-three market the fair probabilities total 300%, not 100%. Scale to that.
- **A total under 100%.** Best prices across venues can total under 100%. That is not a margin. It may be an arbitrage.

## What the fair price is for

Edge = fair probability × available price - 1. An illustration. At a fair probability of 23.81% and an available price of 4.40, the edge is 0.2381 × 4.40 - 1 = 4.8%. [Value betting bot](/trading-api/value-betting-bot) takes it from there.

## Where the TerminalUp Trading API fits

A no-vig price needs every outcome of a market at the same moment and on the same basis. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is implied probability?**
The chance of an outcome that a price implies. It is 1 divided by the decimal price. Odds of 2.50 imply 40%.

**What does no-vig mean?**
A price with the margin taken out. It is the market's own estimate of the fair price.

**How do I convert American odds to implied probability?**
For plus odds, 100 ÷ (odds + 100). For minus odds, odds ÷ (odds + 100), using the number without the minus sign. So +150 is 40% and -150 is 60%.

**Is the no-vig price the true probability?**
No. It is one market's estimate, and it depends on the method used to take out the margin.

Last reviewed: December 21, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
