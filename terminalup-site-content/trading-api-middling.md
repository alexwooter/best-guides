path: /trading-api/middling
title: Middling: how a bot finds and takes a middle
meta_title: Middling in Sports Betting: How a Bot Finds a Middle | TerminalUp
meta_description: A middle is two bets on opposite sides at different lines, so a result in between wins both. The math, the break-even chance and the rules a bot needs.

# Middling: how a bot finds and takes a middle

**A middle is two bets on opposite sides of the same game at different lines, placed so that a result between the two lines wins both. When the result misses the gap, one bet wins, the other loses and you pay a small cost. A bot finds middles by pairing lines across venues, pricing the miss and the gap, and sending both orders at the same moment.**

## A middle in one table

An illustration. $1,000 on Home -2.5 at 1.95 on one venue. $1,000 on Away +3.5 at 1.95 on another.

| Home wins by | Home -2.5 | Away +3.5 | Result |
| --- | --- | --- | --- |
| 4 or more | +$950 | -$1,000 | -$50 |
| Exactly 3 | +$950 | +$950 | +$1,900 |
| 2 or fewer, or Away wins | -$1,000 | +$950 | -$50 |

## The break-even chance

Break-even chance = miss cost ÷ (miss cost + middle gain).

- Miss cost: $50. Middle gain: $1,900.
- 50 ÷ (50 + 1,900) = 2.56%.

If the game lands on 3 more often than 2.56% of the time, the pair has positive expected value.

## Where the chance comes from

Your model can give it. So can the market. Take the no-vig probability that Home covers -2.5. Subtract the no-vig probability that Home covers -3.5. What is left is the chance that Home wins by exactly 3.

An illustration. The no-vig prices say Home covers -2.5 in 50% of games and -3.5 in 41%.

- Chance of the gap: 50% - 41% = 9%.
- Expected value: 9% × 1,900 - 91% × 50 = 171 - 45.50 = $125.50 on $2,000 staked.

That is an expected value, not a result. Here the pair loses $50 in 91 games of 100. The steps: [Implied probability and no-vig price](/trading-api/implied-probability-no-vig).

Where points come in fixed sizes, some margins are far more common than others. Traders call them key numbers. A gap that holds one is worth more than a wider gap without one.

## Three kinds of middle

| Kind | Example | In the gap |
| --- | --- | --- |
| Full middle | Home -2.5 and Away +3.5 | Both bets win |
| Push middle | Home -3 and Away +3.5 | One wins, one is refunded |
| Totals middle | Over 44.5 and Under 46.5 | Both win on 45 or 46 |

When both prices are above 2.00, a miss gains too. That pair is an arbitrage with a middle on top.

## How a bot finds a middle

1. **Collect the lines.** For one game, read every spread and total on every venue, main and alternate.
2. **Pair them.** The favorite at -x with the underdog at +y on another venue, y greater than x. Over a with Under b, b greater than a.
3. **Price the miss.** Use prices after fees.
4. **Price the gap.** From the model, or from no-vig prices on the lines in between.
5. **Compare.** Keep the pair only if the chance of the gap beats the break-even chance by your margin.
6. **Check size.** The smaller of the two books sets the stake.

## How a bot takes it

- **Send both orders at the same moment.** One leg on its own is a plain bet on one side.
- **Read the fills.** If one leg fills in part, cut the other to match.
- **Read the settlement rules.** Both legs must settle on the same final score. Venues differ on whether overtime counts.
- **Or build it in two steps.** Hold one side and take the other when the line moves. The second leg is a hedge at a different line: [Hedging a position through an API](/trading-api/hedging-a-position).

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

Your code pairs the lines and prices the gap. The API reads the books and places both orders. You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is middling in sports betting?**
Betting both sides of a game at different lines, so that a result between the lines wins both bets.

**Is a middle the same as an arbitrage?**
No. An arbitrage gains on every result. A middle takes a small loss on most results for a large gain on a few.

**What is a push middle?**
One line is a whole number. If the result lands on it, that bet is refunded and the other bet wins.

**Can a bot middle in play?**
Yes. Live lines move fast, so a gap can open and close in seconds. Both orders have to go out together.

Last reviewed: December 29, 2026. The examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
