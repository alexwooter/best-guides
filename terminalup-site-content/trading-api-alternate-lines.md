path: /trading-api/alternate-lines
title: Alternate lines: finding the best-value line in code
meta_title: Alternate Lines: How to Find the Best-Value Line in Code | TerminalUp
meta_description: An alternate line moves the spread or total and the price together. How to compare lines by expected value, price a half point and pick one in code.

# Alternate lines: finding the best-value line in code

**An alternate line is the same spread or total at a different number, with a different price. Prices at different lines do not compare directly. A bot gives each line a win chance, works out the expected value at the price on offer and takes the line with the most. That line is often not the main one.**

## One game at five lines

An illustration. Home on the spread. The chances come from a model.

| Line | Price | Model chance | Break-even chance | Expected value per $1 |
| --- | --- | --- | --- | --- |
| Home -1.5 | 1.62 | 61% | 61.73% | -1.2% |
| Home -2.5 | 1.80 | 57% | 55.56% | +2.6% |
| Home -3.5 | 2.06 | 49% | 48.54% | +0.9% |
| Home -4.5 | 2.25 | 44% | 44.44% | -1.0% |
| Home -6.5 | 2.70 | 36% | 37.04% | -2.8% |

- Break-even chance = 1 ÷ price.
- Expected value per $1 = chance × price - 1.

The main line is -3.5, the one priced closest to 2.00. The most value is at -2.5: 0.57 × 1.80 - 1 = +2.6%.

2.70 at -6.5 is not a better price than 1.80 at -2.5. It is a different bet that wins less often. Expected value puts every line in one unit.

## Where the chance for each line comes from

- **Your model.** A model that gives the chance of every final margin prices every line in one pass.
- **The market.** Take the no-vig price at each line on the venue you trust most as the fair chance. Then look for a venue that pays more on the same line. The steps: [Implied probability and no-vig price](/trading-api/implied-probability-no-vig).

## What a half point is worth

The gap in chance between two neighboring lines is the chance that the result lands on the number between them.

- The model: 57% - 49% = 8%. Home wins by exactly 3 in 8 games of 100.
- The market: 55.56% - 48.54% = 7.02 points between the two break-even chances.

The market sells the move across 3 for about 7 points. The model says it is worth 8. That gap is the value at -2.5.

Some margins are far more common than others. A half point that crosses one is worth more. The same idea from the other side: [Middling](/trading-api/middling).

## A line that can push

A whole number line returns the stake when the result lands on it. An illustration. Home -3 at 1.92. Win 49%, push 8%, lose 43%.

- Expected value per $1 = win chance × (price - 1) - lose chance.
- 0.49 × 0.92 - 0.43 = +2.1%.

A quarter line splits the stake. Home -2.75 is half on -2.5 and half on -3.

## In code

```
from decimal import Decimal

def best_line(lines):
    rows = []
    for line, price, chance in lines:
        ev = Decimal(chance) * Decimal(price) - 1
        rows.append((ev, line, price))
    return max(rows)

best_line([("-1.5", "1.62", "0.61"), ("-2.5", "1.80", "0.57"),
           ("-3.5", "2.06", "0.49"), ("-4.5", "2.25", "0.44"),
           ("-6.5", "2.70", "0.36")])
```

This returns an expected value of 0.0260 at -2.5, price 1.80.

## What the bot checks

1. **Every line on every venue.** One venue's alternate is another venue's main line. Keep the best price after fees at each line.
2. **The size.** Use the average price for your stake, not the top price.
3. **One game, one exposure.** Two lines on the same side mostly win and lose together. Size them under one cap.
4. **The stake.** Kelly stake = expected value ÷ (price - 1). At -2.5 that is 0.026 ÷ 0.80 = 3.25%. The same expected value at a price of 2.70 gives 0.026 ÷ 1.70 = 1.53%. See [Kelly staking](/trading-api/kelly-staking).
5. **The settlement rules.** Venues differ on whether overtime counts.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

Your code gives each line a chance and picks one. The API reads the books and places the order. You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is an alternate line?**
The same spread or total at a different number than the main line, with a price that moves to match.

**Are alternate lines worth betting?**
Only when the price pays more than the chance. Work out the expected value at each line.

**How do you compare two alternate lines?**
By expected value: chance × price - 1. Prices alone do not compare, because each line is a different bet.

**What is a half point worth?**
The chance that the result lands on the number it crosses.

Last reviewed: December 30, 2026. The examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
