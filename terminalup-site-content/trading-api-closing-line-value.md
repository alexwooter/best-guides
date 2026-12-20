path: /trading-api/closing-line-value
title: Closing line value for API traders
meta_title: Closing Line Value (CLV) for API Traders | TerminalUp
meta_description: Closing line value compares your fill price with the last price before the start. The formula, the margin fix and how to measure it from order records.

# Closing line value for API traders

**Closing line value (CLV) is the gap between the price you filled at and the last price before the event started. To measure it, divide your average fill price by the closing price with the margin taken out, then subtract one. A positive number over hundreds of bets says your prices beat the market's final view. It measures price, not profit.**

## The formula

CLV = fill price ÷ fair closing price - 1.

The fair closing price is the close with the margin taken out. An illustration. You fill at 2.06. The market closes at 1.92 on both sides.

- Implied probabilities: 1 ÷ 1.92 = 52.08% each. Together 104.17%.
- Divide each by the total: 50% and 50%.
- Fair closing price: 2.00.
- CLV = 2.06 ÷ 2.00 - 1 = 3%.

Against the raw close of 1.92 the same fill looks like 7.3%. The extra is the margin, not skill. Always take it out.

A lopsided close works the same way. A close of 1.20 and 4.80 gives fair prices of 1.25 and 5.00.

## What to save for every order

| Field | Why |
| --- | --- |
| Market id and side | To find the same market at the close |
| Fair price when the order went out | What the model said |
| Filled size and average fill price | The position you hold |
| Fill time | To group by time before the start |
| Closing price, both sides | To take out the margin |

## Use the fill, not the screen

CLV on the price you saw flatters the bot. Use the price you got.

An illustration. An order fills $600 at 2.08 and $400 at 2.03.

- Average fill price: (600 × 2.08 + 400 × 2.03) ÷ 1,000 = 2.06.
- Against a fair close of 2.00, CLV is 3%. The screen price of 2.08 would have said 4%.

An order that did not fill has no CLV, so track the fill rate next to it. See [Partial fills](/trading-api/partial-fills).

## Weight it by stake

An illustration with three orders.

| Order | Stake | Fill price | Fair close | CLV |
| --- | --- | --- | --- | --- |
| 1 | $1,000 | 2.06 | 2.00 | +3.0% |
| 2 | $500 | 1.95 | 2.00 | -2.5% |
| 3 | $1,500 | 1.30 | 1.25 | +4.0% |

- Simple average: (3.0 - 2.5 + 4.0) ÷ 3 = 1.5%.
- Weighted by stake: (1,000 × 3.0 - 500 × 2.5 + 1,500 × 4.0) ÷ 3,000 = 2.58%.

The weighted number follows the money at risk. Split it by sport, market type, venue and hours before the start.

## Which close to use

- **A sharp market's close.** One venue known for sharp prices, such as Pinny, with the margin taken out.
- **The best close across venues.** The best price on each side at the start, fees inside.

Pick one and keep it. Numbers from two benchmarks cannot be compared. Fix the moment as well: the last price before the scheduled start.

In-play bets have no closing line. Compare the fill with the price a set time later, and use the same gap on every bet.

## What CLV does not tell you

- **It is not a result.** A bet that beat the close can lose.
- **It needs volume.** Ten bets say nothing. Hundreds start to.
- **Your own orders move the price.** A large fill can push the close toward your side and flatter the number.
- **It is before your costs.** Set it against commission and any fee that is not already inside the price.

## Where the TerminalUp Trading API fits

Measuring CLV takes a fill record and a closing price for the same market. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues. The fill and the close match with no lookup table.
- Venue fees are already inside the prices.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is closing line value?**
The difference between the price you got and the final price before the event started, as a percentage.

**What is a good CLV?**
No single number fits every market. Look for a positive figure, after the margin is taken out and after your costs, across hundreds of bets.

**Does positive CLV mean profit?**
No. It is evidence that your prices were good. Results still vary bet by bet.

**How is CLV different from edge?**
Edge compares the price with your own fair price when the order goes out. CLV compares the fill with the market's last price. See [Value betting bot](/trading-api/value-betting-bot).

Last reviewed: December 20, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
