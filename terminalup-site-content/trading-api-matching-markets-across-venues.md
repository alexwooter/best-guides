path: /trading-api/matching-markets-across-venues
title: Matching the same market across venues
meta_title: Matching the Same Market Across Venues: Event Mapping | TerminalUp
meta_description: How a bot matches one game and one market across sportsbooks, exchanges and prediction markets: events, lines, outcomes and settlement rules, with numbers.

# Matching the same market across venues

**No two venues share an id for the same game. To match a market across venues, match the event first, then the market, then the outcomes, then the settlement rules. A pair is the same market only when all four agree. A wrong match looks like an arbitrage on the screen and is two unrelated bets in the account.**

## The four things that must agree

| Layer | What to compare | Where it goes wrong |
| --- | --- | --- |
| Event | League, start time, both participants | A doubleheader. A reserve or women's side with the club's name. A rescheduled game. |
| Market | Type, period and line | Full game against first half. -2.5 against -3. |
| Outcome | Which side each selection is | Home and away listed in the opposite order. A yes or no question asked the other way round. |
| Settlement | Overtime, voids, what counts as a result | One venue counts overtime. The other stops at regulation time. |

## The steps

1. **Clean the names.** Lower case, no punctuation. Then map each name through an alias table to one team id. "LA Lakers", "L.A. Lakers" and "Los Angeles Lakers" become one id.
2. **Narrow the field.** Compare only events in the same league whose start times sit within a set window.
3. **Match both participants by id.** Text similarity can suggest a pair. It never confirms one.
4. **Match the market.** Type, period and line must be equal, not close.
5. **Map the outcomes.** Record which selection on one venue is which on the other.
6. **Compare the rules.** Store each venue's settlement rule as a field and require it to match.
7. **Check the price.** The same market trades at close to the same price everywhere. A matched pair far apart is more often a bad match than a gift.
8. **Send the rest to a person.** Store every confirmed pair.

## A false match, in numbers

An illustration with made-up prices. A bot pairs two hockey markets by team name alone.

- Venue A: Home to win, overtime included, at 2.10.
- Venue B: Away to win, regulation time only, at 2.05.

The implied probabilities add up to 1 ÷ 2.10 + 1 ÷ 2.05 = 96.4%. Under 100% reads as an arbitrage. The bot puts $500 on each.

| Result | Venue A | Venue B | Total |
| --- | --- | --- | --- |
| Home wins, in regulation or after | +$550 | -$500 | +$50 |
| Away wins in regulation | -$500 | +$525 | +$25 |
| Tied after regulation, Away wins after | -$500 | -$500 | -$1,000 |

Say the third row comes up in 10 games of 100 and the other 90 split evenly.

- 45 × 50 + 45 × 25 - 10 × 1,000 = 2,250 + 1,125 - 10,000 = -$6,625 on $100,000 staked.

The two markets were never the same market. The steps for a real pair: [How to build a sports arbitrage bot](/trading-api/sports-arbitrage-bot).

## Ids, not names

Names are for the first match only. After that, work from ids.

- **Store three ids per venue:** the event, the market and the outcome.
- **Key everything on them.** Prices, orders, fills and positions.
- **Match once and reuse.** Check a stored pair again only when a start time or a line changes.

## What breaks a table that worked yesterday

- **A new season.** Promoted teams, renamed teams, new leagues.
- **A new market type.** The table has no type for it.
- **A moved game.** The new start time falls outside the window.
- **A venue changes its wording.** Every alias for that venue goes stale at once.

Count the events on each venue that match nothing, every day. A sudden jump means the table broke, not that the schedule changed.

The upkeep never ends: [Build venue integrations yourself, or use one trading API](/trading-api/build-vs-buy).

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- One market id per market across venues. Your code never matches team names between books.
- WebSocket for live order books. REST for orders and account data.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Why do venues use different ids for the same game?**
Each venue builds its own list of events. There is no shared registry.

**Can fuzzy matching on team names match events on its own?**
No. It suggests pairs. League, start time and both participants confirm them, or a person does.

**What is the most expensive matching mistake?**
Pairing two markets that settle by different rules. It looks like an arbitrage and can lose both bets.

**Do I need a mapping table with the TerminalUp Trading API?**
No. The API gives one market id per market across venues.

Last reviewed: January 1, 2027. The examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
