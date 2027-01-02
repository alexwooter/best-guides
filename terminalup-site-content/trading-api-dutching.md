path: /trading-api/dutching
title: Dutching in code: staking across several outcomes
meta_title: Dutching Explained: Stakes, Formula and Code | TerminalUp
meta_description: Dutching backs several outcomes of one market so each returns the same amount. The stake formula, the one check before you bet, and the code for a bot.

# Dutching in code: staking across several outcomes

**Dutching is backing two or more outcomes of one market, with stakes sized so that each one returns the same amount. The stake on each outcome is the total stake × (1 ÷ its price) ÷ the sum of every 1 ÷ price. It turns several prices into one combined price. It adds no value by itself, and it can hide a bad leg inside a good average.**

## The formula

An illustration. A bot backs three teams to win a division with $1,000 in total. Decimal odds, fees inside.

| Outcome | Price | 1 ÷ price | Stake | Return if it wins |
| --- | --- | --- | --- | --- |
| Team A | 4.00 | 25.00% | $460.47 | $1,841.88 |
| Team B | 5.50 | 18.18% | $334.88 | $1,841.84 |
| Team C | 9.00 | 11.11% | $204.65 | $1,841.85 |
| Total | | 54.29% | $1,000.00 | |

- Combined price = 1 ÷ 54.29% = 1.842.
- If A, B or C wins, the profit is about $842. Rounding moves it by a few cents.
- If any other team wins, the loss is $1,000.

To aim for a fixed return instead, divide it by each price. A $2,000 return needs $500.00 on A, $363.64 on B and $222.22 on C, $1,085.86 in all.

## Check every leg, not only the total

54.29% is the break-even chance for the three together. Suppose your model says 57%. The bet looks good: 0.57 × 1.842 - 1 = +5.0%.

By leg:

| Outcome | Price | Model chance | Expected value per $1 |
| --- | --- | --- | --- |
| Team A | 4.00 | 28% | +12.0% |
| Team B | 5.50 | 19% | +4.5% |
| Team C | 9.00 | 10% | -10.0% |

Team C loses money on average. Drop it and dutch A and B alone:

- Sum: 25.00% + 18.18% = 43.18%. Combined price: 2.3158.
- Chance: 28% + 19% = 47%.
- Expected value: 0.47 × 2.3158 - 1 = +8.8%.

The rule: price each leg first. Dutch only those that pass alone.

## Dutching or arbitrage

Same formula. The sum and the cover decide what you hold.

| What you back | Sum of 1 ÷ price | What it is |
| --- | --- | --- |
| Some of the outcomes | Under 100% | A bet that one of them wins |
| Every outcome | Under 100% | An arbitrage |
| Any set | Over 100% | A loss whatever wins |

The two-sided case is in [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

## In code

```
from decimal import Decimal, ROUND_DOWN

def dutch(total, prices):
    inv = [1 / Decimal(p) for p in prices]
    combined = 1 / sum(inv)
    cent = Decimal("0.01")
    stakes = [(Decimal(total) * i * combined).quantize(cent, ROUND_DOWN)
              for i in inv]
    return combined, stakes

dutch("1000", ["4.00", "5.50"])
```

This returns a combined price of 2.3158 and stakes of 578.94 and 421.05. Rounding down keeps the total inside the budget.

## What breaks a dutch

1. **Outcomes that can both win.** Only one may win for the formula to hold. A home win and over 2.5 goals can both land.
2. **Dead heats and voids.** Both change the return. Read each venue's settlement rule.
3. **Thin books.** Use the average price for the stake, not the top price. That price changes the split, so work it out again until it settles.
4. **A leg that does not fill.** You now hold a bet on the other legs. Keep the filled stakes and size the rest again at the new prices: [Partial fills](/trading-api/partial-fills).
5. **Legs sent one by one.** Prices move in between.

## Equal return is a choice

Dutching does not put the most money where the edge is. In the example, [Kelly staking](/trading-api/kelly-staking) would put a larger share on Team A, the leg with the bigger edge.

## Where the TerminalUp Trading API fits

The best price on each outcome is often on a different venue. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues. Venue fees are already inside the prices.
- REST for orders and account data. WebSocket for live order books.
- 0.5% commission on trades. No subscription.

Your code picks the legs and the stakes. You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is dutching in betting?**
Splitting one stake across several outcomes of the same market so each of them returns the same amount.

**How do you calculate dutching stakes?**
Total stake × (1 ÷ price) ÷ the sum of 1 ÷ price for every outcome you back.

**Is dutching profitable?**
Only when the outcomes you back win more often than their prices need. The staking adds no edge.

**What is the difference between dutching and arbitrage?**
Dutching can leave outcomes uncovered. Arbitrage covers every outcome for less than 100%.

Last reviewed: January 2, 2027. The examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
