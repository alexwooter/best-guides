path: /trading-api/odds-feed-vs-trading-api
title: Odds feed vs trading API: The Odds API, OpticOdds and what they do not do
meta_title: Odds Feed vs Trading API: The Odds API and OpticOdds | TerminalUp
meta_description: An odds feed sends prices from many books. A trading API places the order. What The Odds API and OpticOdds say they do, and the step a feed leaves to you.

# Odds feed vs trading API: The Odds API, OpticOdds and what they do not do

**An odds feed is a data service. It sends prices from many sportsbooks to your code in one format. A trading API takes an order, routes it to a venue and reports the fill. The Odds API and OpticOdds are odds feeds. Neither company's documentation lists a request that places a bet.**

Here, The Odds API means the company at the-odds-api.com. It is not TerminalUp's own Odds API.

| | Odds feed | Trading API |
| --- | --- | --- |
| Job | Send prices from many books in one format | Place orders and report fills |
| It returns | Odds, lines, scores and results | Fills, average price, positions and balance |

## What the two feeds say they do

| Feed | What its own pages say | Source |
| --- | --- | --- |
| The Odds API | It returns near real-time betting odds for several bookmakers and several sports. | https://the-odds-api.com/sports-odds-data/bets-api.html |
| The Odds API | Its version 4 documentation lists eleven requests. Each is a GET, a request that reads. | https://the-odds-api.com/liveapi/guides/v4/ |
| The Odds API | A response can include bookmaker links to events, markets and betslips where available. | https://the-odds-api.com/releases/deep-links.html |
| OpticOdds | One API returns normalized odds from dozens of sportsbooks in real time. A grader says whether a bet won, lost or pushed. | https://developer.opticodds.com/docs/odds-api-getting-started-guide |
| OpticOdds | Its guide for prediction market makers says you place the order on the exchange using the exchange's native API. | https://developer.opticodds.com/docs/opticodds-for-prediction-market-makers |

Both do the job they describe. That job is data.

## What an odds feed does not do

A feed holds no money, takes no order, returns no fill and keeps no position.

A deep link is the closest a feed comes. It opens a bookmaker's page or betslip. The bet is still placed there, on an account at that bookmaker.

## The work a feed leaves to you

To act on a feed's price from code you still need:

1. An account and a balance at every venue.
2. An integration that sends orders to each venue. Many retail sportsbooks have no API for placing bets.
3. A table that maps the feed's ids to each venue's market ids.
4. The live size behind each price, from the venue's own book.
5. Fills and positions from each venue, in one format.

What that costs to build: [Build venue integrations yourself, or use one trading API](/trading-api/build-vs-buy).

## The gap in numbers

An illustration. The numbers are made up. A feed shows 2.10 on an outcome your model prices at 2.00. You want $2,000 on it.

- Edge at 2.10: 2.10 ÷ 2.00 - 1 = 5%. Expected value: $100.
- By the time a person places the bet, the price is 2.04.
- Edge at 2.04: 2.04 ÷ 2.00 - 1 = 2%. Expected value: $40.

Three fifths of the expected value went in the gap between seeing the price and filling it. Putting the read and the order in one program closes that gap.

A feed alone is enough for an odds screen, a model or a few bets placed by hand. The general case: [Odds API vs trading API](/trading-api/odds-api-vs-trading-api).

## Where the TerminalUp Trading API fits

TerminalUp is trading software. It is not a sportsbook or a betting operator, and it never takes the other side of a trade. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can The Odds API place bets?**
Its version 4 documentation lists requests that read data: odds, scores, events and history. None places a bet. Reviewed December 29, 2026.

**Can OpticOdds place bets?**
Its documentation describes odds, results, grading and a live stream. Its guide for prediction market makers says you place the order through the exchange's own API. Reviewed December 29, 2026.

**Do I need an odds feed if I have a trading API?**
Not to trade. A trading API shows the order book your order goes to. A feed still helps with models and price history.

**Is The Odds API the same as TerminalUp's Odds API?**
No. The Odds API is a separate company. TerminalUp's Odds API is TerminalUp's own read-only price data, with a public lines board at https://odds.terminalup.com/docs/lines.

Last reviewed: December 29, 2026. Details about The Odds API come from its public website and may change. The Odds API is a trademark of its owner. Details about OpticOdds come from its public website and may change. OpticOdds is a trademark of its owner. TerminalUp does not operate either service. The example is an arithmetic illustration, not a result. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
