path: /trading-api/sports-arbitrage-bot
title: How to build a sports arbitrage bot
meta_title: How to Build a Sports Arbitrage Bot | TerminalUp
meta_description: What a sports arbitrage bot does, the math, why finding an arb is the easy part, and what an API needs so both sides fill. With real numbers from 1,181 live markets.

# How to build a sports arbitrage bot

**A sports arbitrage bot watches the same market on several venues, finds the moments when the best price on each side adds up to less than 100%, and buys both sides at once. Finding those moments is the easy part. Filling both sides before one of them moves is the whole job, and it takes an API that places orders, not a scanner that shows them.**

## The math

Turn each price into an implied probability. Add the best price on each side.

- Decimal odds: implied probability = 1 ÷ odds.
- Under 100% in total: an arbitrage. The gap is the margin.
- Stake on each side = total stake × that side's implied probability ÷ the total.

Example. One side at +116 is 46.30%. The other at -112 is 52.83%. Together 99.13%. On $1,000 the split is $467.04 and $532.96. Either result returns $1,008.81. The profit is $8.81 before fees.

## How often it happens

On November 27, 2026 at 4:51 PM ET we read every main market on the public TerminalUp lines board: 1,181 two-sided markets across American football, basketball and soccer. We took the best price on each side of each market.

| Best prices added up to | Markets | Share |
| --- | --- | --- |
| Under 100% | 1 | 0.1% |
| 100.5% or less | 30 | 2.5% |
| 101% or less | 158 | 13.4% |
| Median market | 102.9% | |

The one market under 100% was an NBA moneyline at 99.8%. The best price on one side had $63.66 behind it. The whole thing was worth 15 cents.

That is the lesson. Before a game, clean arbitrage across good venues is rare and small. It shows up when venues disagree for a few seconds, mostly in play, and it is gone before a screen refreshes. A bot built on a snapshot finds nothing. A bot built on a stream and an order API has a chance.

Source: TerminalUp public lines board, https://odds.terminalup.com/docs/lines

## What the bot has to do

1. **Scan.** Check every market update, not every minute. One share of each side must cost less than the pair pays.
2. **Size.** Walk down both order books. Stop adding size when the next dollar no longer clears your minimum edge after fees.
3. **Check again.** Read both prices in the moment you send. If the arbitrage is gone, nothing has been bet.
4. **Send both sides together.** Not one, then the other. Together.
5. **Read the fills.** What filled is the trade. What you asked for is not.
6. **Prove it.** Compute the result for either outcome from the real fills, fees included. Only a positive worst case counts.
7. **Settle.** Record what each side paid when the game ends.

## What goes wrong

- **One side fills and the other does not.** Now you hold a bet, not an arbitrage. Decide in advance whether you chase the second side or let the first one ride.
- **Fees eat the margin.** A 0.9% gap is not a profit if the two sides cost 1% to trade.
- **The top of the book is thin.** $60 at the quoted price does not carry a $5,000 stake.
- **Rules differ.** Two venues can settle the same game differently on overtime, a postponement or a void. Read both rule sets before you pair them.
- **A venue changes your limits.** Many sportsbooks restrict accounts that only take off-market prices.

## What you need from an API

- One market id per market across venues, so pairing is not guesswork.
- A live order book stream with size at each level.
- Prices with venue fees already inside, or a way to quote them.
- Orders you can send at the same moment on different venues.
- A position report to prove the result against.

## ArbTaker

ArbTaker is the high-frequency trading division of TerminalUp Inc. It trades arbitrage across venues, pre-game and in play, and every order it places goes through the TerminalUp Trading API. More: https://terminalup.com/arbtaker

The same API is open to approved traders. It is private, by application, and the highest-volume traders go first: https://terminalup.com/trading-api/apply

## FAQ

**Is sports arbitrage risk-free?**
No. The math is risk-free only if both sides fill at the prices you saw. One missed side, a fee you did not count or a different settlement rule turns it into a normal bet.

**Can a bot do arbitrage with an odds API alone?**
It can find it. It cannot capture it. Capturing needs an API that places orders.

**How much does an arbitrage pay?**
Usually well under 1% of the stake before fees, on small size. The return comes from doing it many times without mistakes.

**Why do arbitrage bettors get limited?**
Many sportsbooks restrict accounts that consistently take prices the rest of the market has moved away from. Exchanges and prediction markets, where you trade against other users, work differently.

**Do I need accounts at every venue?**
With venue APIs, yes. On TerminalUp, no. You fund one TerminalUp account. Orders route to venues from it.

Last reviewed: December 16, 2026. Market figures are a single snapshot and change constantly. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
