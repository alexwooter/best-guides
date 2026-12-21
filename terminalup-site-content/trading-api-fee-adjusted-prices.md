path: /trading-api/fee-adjusted-prices
title: Fee-adjusted prices: why headline odds mislead
meta_title: Fee-Adjusted Prices: Why Headline Odds Mislead | TerminalUp
meta_description: Two venues can show the same odds and pay different amounts. How to turn any price into its fee-adjusted form before you compare, with worked numbers.

# Fee-adjusted prices: why headline odds mislead

**A fee-adjusted price is what a price pays once the venue's fee is counted. Two venues can show 2.10 on the same outcome and pay different amounts, because one has its fee inside the price and the other takes it from your winnings. Convert every price to its fee-adjusted form before you compare venues, measure edge or look for arbitrage.**

## Three ways a venue charges

| How the venue charges | Fee-adjusted decimal price |
| --- | --- |
| Margin inside the odds | The price shown |
| Commission on winnings, at rate c | 1 + (price - 1) × (1 - c) |
| Fee on each contract | 1 ÷ (contract price + fee) |

A sportsbook is the first kind. The price it shows is the price it pays. Its margin is a separate question: see [Implied probability and no-vig price](/trading-api/implied-probability-no-vig).

## Worked numbers

These are illustrations. The rates are made up and are no venue's rates.

- **Commission on winnings.** The price is 2.10 and the venue keeps 3% of winnings. 1 + 1.10 × 0.97 = 2.067.
- **Fee on each contract.** A contract that pays $1 costs 48 cents plus a 1 cent fee. 1 ÷ 0.49 = 2.041. The headline, 1 ÷ 0.48, was 2.083.

## One outcome, three venues

| Venue | Headline price | Fee | Fee-adjusted price |
| --- | --- | --- | --- |
| A | 2.10 | 3% of winnings | 2.067 |
| B | 48 cents, or 2.083 | 1 cent a contract | 2.041 |
| C | 2.06 | Inside the price | 2.060 |

By headline the order is A, B, C. By fee-adjusted price it is A, C, B. A bot that ranks by headline sends its second order to the worst price on the board.

## An arbitrage that is not there

An illustration. One venue shows 2.05 and keeps 3% of winnings. Another shows 1.97 on the other side, fees inside.

- Headline: 1 ÷ 2.05 + 1 ÷ 1.97 = 48.78% + 50.76% = 99.54%. Under 100%, so it looks like an arbitrage.
- Fee-adjusted: 2.05 becomes 2.0185. 1 ÷ 2.0185 + 1 ÷ 1.97 = 49.54% + 50.76% = 100.30%.

Over 100% there is nothing to take. Split the stake to return the same on both sides and the pair loses about 0.3% whichever side wins. More: [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

## How three venues describe their fees

| Venue | What its public pages say | Source |
| --- | --- | --- |
| Betfair Exchange | Commission is charged only on net winnings on a market. Losing bets pay none. | https://support.betfair.com/app/answers/detail/413-exchange-what-is-commission-and-how-is-it-calculated/ |
| Kalshi | The trading fee is worked out from the contract price and the number of contracts, and rounded up. There is no settlement fee. | https://kalshi.com/docs/kalshi-fee-schedule.pdf |
| Polymarket | Only takers pay. The fee varies with the share price and is applied when the trade matches. | https://docs.polymarket.com/trading/fees |

This page does not repeat their rates. Rates change, so read each venue's own page.

## Rules for a bot

- **Keep a fee model for every venue and market.** Fees can differ by market on one venue.
- **Convert on every price update.** Compare, rank and size on fee-adjusted prices only.
- **Convert before you measure edge.** Edge on a headline price is overstated.
- **Record the fee on every fill.** Check it against the model.
- **Count the costs no price shows.** Deposit, withdrawal and currency charges belong in your results.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets. Venue fees are already inside the prices, so two prices for the same market compare as they stand.

- WebSocket for live order books. REST for orders and account data.
- One market id per market across venues.
- Pinny prices are in the order book.
- 0.5% commission on trades. No subscription. Count it in your minimum edge.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What is a fee-adjusted price?**
The price after the venue's fee is counted. It is the number to compare across venues.

**How do I adjust odds for exchange commission?**
Fee-adjusted price = 1 + (price - 1) × (1 - commission rate). At 2.10 and an illustrative 3%, that is 2.067.

**Is a prediction market price already a probability?**
Before fees, yes. Add the fee to the contract price first. A 48 cent contract with a 1 cent fee costs 49 cents.

**Why does my scanner show arbitrage that loses money?**
Often it compares headline prices. Convert both sides first and check that the total is still under 100%.

Last reviewed: December 21, 2026. Details about Betfair Exchange, Kalshi and Polymarket come from their public websites (the three source links above) and may change. Betfair, Kalshi and Polymarket are trademarks of their owners. TerminalUp does not operate any of these venues. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
