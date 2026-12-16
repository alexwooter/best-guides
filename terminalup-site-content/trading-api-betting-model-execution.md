path: /trading-api/betting-model-execution
title: From model to market: connecting a betting model to execution
meta_title: Connecting a Betting Model to Execution | TerminalUp
meta_description: A model gives you a fair price. Execution decides what you keep. The steps from model output to filled order, where edge leaks, and what to measure.

# From model to market: connecting a betting model to execution

**A betting model produces a fair price. Execution is everything after that: finding the best available price, sizing the order, getting it filled and recording what you really got. Most teams spend years on the model and an afternoon on execution. The gap between the two is where a winning model turns into a break-even account.**

## The pipeline

1. **Fair price.** Your model says a team wins 54% of the time. Fair odds are 1 ÷ 0.54 = 1.852.
2. **Available price.** The best price across venues is 1.95, with fees already inside.
3. **Edge.** 0.54 × 1.95 − 1 = 5.3% expected return on the stake.
4. **Size.** Your staking rule turns 5.3% into a dollar amount, capped by what the book can take at that price.
5. **Order.** Side, size and the worst price you accept.
6. **Fill.** What actually traded, and at what average price.
7. **Record.** Model price, fill price and the closing price, saved together.

Steps one to three are modeling. Steps four to seven are execution. A trading API does four to seven in the time it takes a person to open a tab.

## Where edge leaks

| Leak | What happens | The fix |
| --- | --- | --- |
| One venue | You take 1.91 when 1.95 was available elsewhere | Compare every venue on every order |
| Delay | The model fires, a person places the bet minutes later | Orders from code |
| Thin books | The price holds $200 and you wanted $5,000 | Size from the order book, split across venues |
| Fees ignored | The edge was 2%, the fees were 2% | Compare fair price to cost with fees inside |
| Limits | The book that had the price cuts your stake | Venues built for volume, and more than one of them |
| Bad records | A partial fill gets booked as full | Record fills, reconcile to positions |

A model with a real 3% edge that gives back 1% on price and 1% on delay is a model with a 1% edge.

## What to measure

- **Slippage.** Fill price against the price you saw when the order went out.
- **Fill rate.** How much of what you sent got filled.
- **Closing line value.** Your fill against the last price before the event started. Beating it over hundreds of bets is the best early sign that the model is real.
- **Time to fill.** From decision to confirmed fill.
- **Edge kept.** Expected return at the model's price against expected return at your real fills.

## What the model needs from an API

- Prices from every venue you can trade, in one format, with fees inside.
- Size at each price level, so staking is based on what is there.
- One id per market across venues, so the model's output maps to an order with no lookup table.
- Orders from code, with a price on each one.
- Fills and positions back as data, for the measurements above.

## Execution on TerminalUp

The TerminalUp Trading API is built for this handoff. Your model decides. The API shows the order book across the sportsbooks, betting exchanges and prediction markets in the TerminalUp directory, takes the order and returns the fill. You fund one TerminalUp account. Orders route to venues from it.

It is private and by application. Teams running real volume go first: https://terminalup.com/trading-api/apply

## FAQ

**Is a good model enough to win?**
No. A model sets the price you should pay. Execution sets the price you do pay. Both have to be good.

**What is closing line value?**
The difference between the price you got and the final price before the event started. Getting better prices than the close, consistently, is evidence of edge.

**How should a model size its bets?**
By a fixed rule tied to edge and bankroll, such as a fraction of Kelly, and never larger than the order book can fill near the quoted price.

**Do I need an API if my model only fires a few times a day?**
Not for speed. You may still want one for price, because comparing every venue by hand on every bet is where most of the leak comes from.

**Can the TerminalUp Trading API take orders from any model?**
Yes. The model can be written in anything. It only has to send a market, a side, a size and a price.

Last reviewed: December 16, 2026. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
