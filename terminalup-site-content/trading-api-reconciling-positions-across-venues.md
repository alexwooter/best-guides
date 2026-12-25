path: /trading-api/reconciling-positions-across-venues
title: Reconciling positions across venues
meta_title: Reconciling Positions Across Venues: A Bot's Daily Check | TerminalUp
meta_description: How a betting bot reconciles: compare its own orders, fills, positions and balance with each venue's report, and stop when they differ.

# Reconciling positions across venues

**Reconciling means comparing your own record of orders, fills, positions and balance with what each venue reports, and explaining every difference. Run it on a schedule and after anything unusual. Key every record on ids, not on names. A difference nobody can explain stops new orders until a person has looked.**

## What to compare

| Check | Your record | The venue's report |
| --- | --- | --- |
| Open orders | Orders you think are resting | Its open orders |
| Fills | Your fill log, by order id | Its fill history |
| Positions | Fills added up by market and side | Its position report |
| Settlement | The result you expect | The settled result |
| Balance | Start balance and every entry since | Its account balance |

## Two records, two jobs

Your ledger says what you meant to do. The venue's report says what you hold and what will be paid. When the two differ, the venue's report is the position. Find the order where the records part, correct the ledger and write down why.

## An illustration

A bot's ledger shows three fills on the home team, one per venue. One position report disagrees.

| Venue | Ledger | Position report | Difference |
| --- | --- | --- | --- |
| A, at 2.10 | $1,500 | $1,500 | $0 |
| B, at 2.08 | $2,000 | $1,400 | $600 |
| C, at 2.05 | $2,000 | $2,000 | $0 |
| Total | $5,500 | $4,900 | $600 |

- Return if it wins, by the ledger: 1,500 × 2.10 + 2,000 × 2.08 + 2,000 × 2.05 = $11,410.
- Return if it wins, by the reports: 1,500 × 2.10 + 1,400 × 2.08 + 2,000 × 2.05 = $10,162.

The ledger overstates the return by $1,248. Venue B's fill history shows the cause. The order filled $1,400 and the other $600 was cancelled. The bot booked it as full: [Partial fills](/trading-api/partial-fills).

A hedge sized from the ledger would have covered $600 that was never on.

## Why records drift

- **A partial fill booked as full.**
- **An unknown result.** A request timed out. The order may be live.
- **A message counted twice.** A stream reconnects and repeats a fill.
- **A void or a changed result.** The venue settled differently from your booking.
- **Fees left out.** The balance drifts a little on every trade.

## Match by id

Give every order your own id before it leaves. Store the venue's order id beside it, and the venue's fill id with every fill. A fill id seen twice is one fill. An order in the venue's list that your ledger lacks is the first thing to chase.

Across venues the same game carries a different id on each. Keep one table that maps them.

## What venues return

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Betfair Exchange | One operation returns your current orders. Another returns settled bets, ordered by settled date, by default for the last 90 days. | https://betfair-developer-docs.atlassian.net/wiki/spaces/1smk3cen4v3lu3yomq5qye0ni/pages/2687158/Betting+API |
| Kalshi | The positions endpoint returns unsettled positions by default. The fills endpoint returns each fill with the id of the order behind it. Settlement records have their own endpoint. | https://docs.kalshi.com/api-reference/portfolio/get-positions |
| Polymarket | Positions for a wallet are public data and need no API key. A status filter selects open, redeemable or closed positions. | https://docs.polymarket.com/api-reference/wallet/list-positions-for-a-user-or-market |

## When it does not match

1. **Stop new orders** on that market: [Risk limits and the stop switch](/trading-api/betting-bot-risk-limits).
2. **Pull the venue's fills** and find the first order where the records part.
3. **Correct the ledger** and record the cause.
4. **A person turns trading back on.**

## Where the TerminalUp Trading API fits

Reconciling alone means a different report at every venue. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues. A ledger keyed on it needs no table of team names.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**What does reconciling positions mean?**
Comparing your own record of orders, fills and balance with the venue's report and explaining every difference.

**How often should a betting bot reconcile?**
Positions and open orders every few minutes while it trades. Balance once a day.

**Which record is right when they differ?**
The venue's report is the position you hold. Correct your ledger to match and record the cause.

**What causes a mismatch?**
A partial fill booked as full, an order with an unknown result, fees left out.

Last reviewed: December 25, 2026. Details about Betfair Exchange, Kalshi and Polymarket come from their public websites (the source links above) and may change. Betfair, Kalshi and Polymarket are trademarks of their owners. TerminalUp does not operate any of these venues. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
