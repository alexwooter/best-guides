path: /trading-api/duplicate-orders
title: Duplicate orders: timeouts, retries and idempotency for a betting bot
meta_title: Duplicate Orders: Timeouts, Retries and Idempotency | TerminalUp
meta_description: Why a betting bot sends the same order twice after a timeout, and how to stop it: a client order id, a lookup before any retry and a ledger of intents.

# Duplicate orders: timeouts, retries and idempotency for a betting bot

**A timeout does not mean the order failed. It means the bot does not know. A bot that resends on every timeout will sooner or later hold the same bet twice. The fix has three parts: give each order your own id before it is sent, look the order up by that id before any retry, and resend only when the lookup shows it never arrived.**

## Three results, not two

| What the bot sees | What happened | What to do |
| --- | --- | --- |
| Accepted, with an order id | The order is in | Record it |
| Rejected, with a reason | The order is not in | Fix the cause or drop it |
| Timeout, dropped connection or server error | Unknown | Look it up before anything else |

## How a duplicate happens

1. The bot sends $1,000 at 2.10.
2. The venue accepts the order and matches it. The answer is lost on the way back.
3. The bot's timer runs out. It sends the order again.
4. The second order matches too.

An illustration. The plan and the risk check both said $1,000. The account now holds 2 × 1,000 = $2,000 on one outcome. The worst loss has doubled.

## The client order id

A client order id is an id your code makes for each order before the first send. In other fields it is called an idempotency key.

- **One per intent.** The decision to place one bet gets one id.
- **Saved first.** Write the intent and its id to your own ledger before the request goes out.
- **Reused on a retry, never for a new order.**

## The retry rule

1. **Send once.**
2. **On an unknown result, look the order up by its id.** Check open orders and recent fills too.
3. **Found: record it.** Do not send.
4. **Not found: wait and look again.** A lookup can lag the order.
5. **Still not found: resend with the same id.** Only if the price still stands.
6. **Cap the tries.** After the cap, stop and alert a person.

## How two venues describe it

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Kalshi | A client order id is optional. An order_already_exists response means the id is already in use. After an unknown result, do not assume the order was rejected and do not resubmit blindly. | https://docs.kalshi.com/getting_started/order_errors |
| Betfair Exchange | The placeOrders request takes an optional customerRef, a unique string of up to 32 characters, used to de-dupe mistaken re-submissions. The time window for de-duplication is 60 seconds. | https://betfair-developer-docs.atlassian.net/wiki/x/PTQp |

The rules differ by venue. Read each venue's own page.

## Other ways a bot doubles up

- **Two copies running.** A restart left the old process alive. Hold one lock per strategy.
- **A replayed queue.** After a restart the bot replays old signals. Check the ledger before every send.
- **A reconnect that repeats messages.** The feed sends one signal twice. Build the id from the signal: market id, side and signal time.
- **A cancel that timed out.** A cancel is unknown too. Confirm it before sending the replacement.

## The backstop

Ids stop most duplicates. A check of positions catches the rest.

- Compare what the venue reports with your ledger on a schedule and after every unknown result: [Reconciling positions across venues](/trading-api/reconciling-positions-across-venues).
- Count an order with an unknown result as filled in the exposure check until you know better: [Risk limits and the stop switch](/trading-api/betting-bot-risk-limits).

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- Read back fills, average price and status for every order.
- 0.5% commission on trades. No subscription.

This page does not describe how the Trading API treats a repeated request. Approved traders get the documentation during onboarding.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Why did my bot place the same bet twice?**
Most often a timeout. The first order went in, the answer was lost and the bot sent it again.

**What is an idempotency key?**
An id sent with a request so that a repeat of the same request is recognized. In trading it is usually called a client order id.

**Is it safe to retry an order after a timeout?**
Not until you have looked it up. A timeout leaves the order's state unknown.

**Does a client order id stop every duplicate?**
No. Venues differ in how long they remember an id. Reconcile positions as a backstop.

Last reviewed: January 1, 2027. Details about Kalshi and Betfair Exchange come from their public websites (the source links above) and may change. Kalshi and Betfair are trademarks of their owners. TerminalUp does not operate either venue. The amounts in the examples are made up, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
