path: /trading-api/betfair-api-alternatives
title: Betfair API alternatives for traders outside the UK
meta_title: Betfair API Alternatives for Traders Outside the UK | TerminalUp
meta_description: What the Betfair Exchange API asks for, where its requests are blocked, and three kinds of alternative for a trader Betfair does not serve.

# Betfair API alternatives for traders outside the UK

**A live Betfair Exchange API key needs a fully verified Betfair account, and Betfair blocks API requests from the IP regions on its restricted list. A trader Betfair does not serve has three kinds of alternative: another exchange's own API, a prediction market API, or one cross-venue trading API. An alternative is a different product with its own rules. It is not a way around a block.**

## What the Betfair API asks for

| Item | What Betfair's developer support pages say |
| --- | --- |
| Application key | Needed for all API requests. Each account gets two. |
| Delayed key | Active from the start. For development and testing. |
| Live key | Inactive until you apply. The account must be fully verified. A one-off activation fee applies, and Betfair's page gives the amount. |

Sources: https://support.developer.betfair.com/hc/en-us/articles/115003864651-How-do-I-get-started and https://support.developer.betfair.com/hc/en-us/articles/115003860331-How-do-I-activate-my-Live-App-Key

## Where it stops

Betfair's support site lists IP regions that cannot reach the API. The list covers countries in Europe, Asia and the Americas, and the page says it is not exhaustive. A request from one of them gets an HTTP 403 error.

Source: https://support.developer.betfair.com/hc/en-us/articles/28271961503516-Which-IP-regions-are-restricted-from-accessing-the-Betfair-API

Being outside the UK is not the test. The test is whether Betfair will open and verify an account for you, and whether your requests reach it. A server in another country does not change who holds the account.

## Three kinds of alternative

| Kind | What you get | What changes |
| --- | --- | --- |
| Another exchange's own API | Back and lay on that exchange's book | A new account and a new integration |
| A prediction market API | Yes and no contracts on sports events | Sides, price format and market list |
| One cross-venue trading API | Sportsbooks, exchanges and prediction markets from one integration | Venue-only features stay with the venue |

## Venues that publish an API

| Venue | Kind | What its own pages say | Source |
| --- | --- | --- | --- |
| Matchbook | Betting exchange | A RESTful API connects tools and applications to its exchange. | https://developers.matchbook.com/docs/getting-started |
| Smarkets | Betting exchange | API access is by application and approval, on a fully registered and verified account. | https://help.smarkets.com/hc/en-gb/articles/34697834941085-Smarkets-API-Access-Integration-T-Cs |
| Kalshi | Prediction market | The exchange API covers real-time market data and trade execution, over REST, WebSocket and FIX. | https://docs.kalshi.com/welcome |
| Polymarket | Prediction market | The CLOB API reads prices and order books, then places and manages orders. | https://docs.polymarket.com/getting-started/api |

Each venue decides who it serves. Read its terms first.

## What changes in your code

A Betfair bot keeps its strategy logic and needs a new adapter. Market ids, fees and settlement rules differ by venue. Compare prices as [fee-adjusted prices](/trading-api/fee-adjusted-prices). On a prediction market the sides change too.

An illustration, before fees. A yes contract at 40 cents is decimal 2.50, because 1 ÷ 0.40 = 2.50. The no contract costs 60 cents.

| | Lay at 2.50 | Buy "no" at 60 cents |
| --- | --- | --- |
| Size | $100 of the backer's stake | 250 contracts |
| At risk | $100 × 1.50 = $150 | 250 × $0.60 = $150 |
| If the outcome does not happen | Win $100 | Paid $250, profit $100 |

A lay becomes a "no". The position is the same.

## Where the TerminalUp Trading API fits

The TerminalUp Trading API is the cross-venue kind. Code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Betfair Exchange, Matchbook, Kalshi and Polymarket are in it. Smarkets is not. A venue in the directory is not open to every trader. Product eligibility and legal availability vary and are confirmed during onboarding.

To rest quotes on one exchange's book, go direct: [Betting exchange APIs compared with one cross-venue API](/trading-api/betting-exchange-api).

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can I use the Betfair API from outside the UK?**
It depends on where you are. A live key needs a fully verified Betfair account, and Betfair blocks API requests from the IP regions on its restricted list.

**Which other betting exchanges have an API?**
Matchbook and Smarkets both document one. Each sets its own access rules.

**Is a cross-venue API a way around a regional block?**
No. Every venue and product has its own rules on who may use it. Product eligibility and legal availability vary and are confirmed during onboarding.

**Can I move a Betfair bot to another API?**
Yes, with a new adapter. Market ids, fees and settlement rules all change.

Last reviewed: December 28, 2026. Details about Betfair Exchange, Matchbook, Smarkets, Kalshi and Polymarket come from their public websites, linked above, and may change. Those names are trademarks of their owners. TerminalUp does not operate any of these venues. The example is an arithmetic illustration, not a result. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
