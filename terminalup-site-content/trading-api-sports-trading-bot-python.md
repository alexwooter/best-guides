path: /trading-api/sports-trading-bot-python
title: Sports trading bot in Python: the structure
meta_title: Sports Trading Bot in Python: The Structure | TerminalUp
meta_description: The five parts of a sports trading bot in Python: market data, strategy, risk, orders and a journal. Venue-neutral code that fits any trading API.

# Sports trading bot in Python: the structure

**A sports trading bot in Python has five parts: a market data reader that holds the order book, a strategy that turns the book into a decision, a risk check that can say no, an order manager that sends orders and tracks fills, and a journal that records all of it. Keep every venue detail behind one interface. The structure is what keeps a mistake small.**

## The five parts

| Part | Job | Without it |
| --- | --- | --- |
| Market data | Hold the latest order book for each market | The strategy trades on a stale price |
| Strategy | Turn the book into a proposed order | There is nothing to send |
| Risk | Approve, shrink or refuse each proposed order | One bug repeats at full speed |
| Order manager | Send the order, follow it to a final state, record the fill | A partial fill is booked as a full one |
| Journal | Write every intent and every result to disk | A crash mid-trade cannot be traced |

## One interface for every venue

Write one small interface and put each venue, or one cross-venue API, behind it. The strategy never learns which.

This is an illustration of the shape. It is not the TerminalUp API reference.

```
from typing import AsyncIterator, Protocol

class Venue(Protocol):
    def stream_books(self, market_ids) -> AsyncIterator: ...
    async def place_order(self, intent, client_id): ...
    async def get_order(self, client_id): ...
    async def positions(self): ...
```

Four methods. The rest of the bot does not change when a venue does.

## The main loop

```
import uuid

async def run(venue, strategy, risk, journal, market_ids):
    async for book in venue.stream_books(market_ids):
        intent = risk.check(strategy.decide(book))
        if intent is None:
            continue
        client_id = str(uuid.uuid4())
        journal.write_intent(client_id, intent)
        order = await venue.place_order(intent, client_id)
        journal.write_result(client_id, order)
```

1. **Intent before order.** If the bot dies in between, the journal still knows what it was about to do.
2. **The bot makes the id.** After a timeout it looks the order up by that id. It does not send again.
3. **Risk sits in the middle.** There is no path around it.

In production the reader and the sender run as separate tasks, so a slow order never blocks the book.

## Money is not a float

A Python float is binary. The Python documentation gives the example: `0.1 + 0.1 + 0.1 - 0.3` is not zero in binary floating point and is exactly zero in `decimal`. Use `Decimal` for every price, stake and balance.

```
from decimal import Decimal

price = Decimal("2.08")   # available, fees included
fair  = Decimal("2.00")   # your fair price
edge  = price / fair - 1  # Decimal("0.04")
```

An illustration. At a fair price of 2.00 and an available price of 2.08 the edge is 4%. With a 2% minimum the order goes to risk.

## State that survives a restart

Bots crash. What matters is what the bot knows on restart.

- Keep the journal on disk. `sqlite3` is in the standard library and is enough.
- On start, look up every intent with no final result by its client id.
- Compare the position report to your own records before the first new order.

## Controls and testing

A stake cap on each order, an exposure cap on each event and each day, and one stop switch, all inside the risk part. [Automated sports betting: what works](/trading-api/automated-sports-betting) has the full list.

Before it trades, run the bot against a fake venue that fills, part fills, rejects and times out. Then go live at the smallest stake and check every fill against the journal.

## Where the TerminalUp Trading API fits

The TerminalUp Trading API goes behind that one interface. It uses WebSocket for live order books and REST for orders and account data, the same split as the interface above. One market id per market across venues means the bot needs no table of team names. Venue fees are already inside the prices.

It reaches the sportsbooks, betting exchanges and prediction markets in the directory at https://terminalup.com/partners. You fund one TerminalUp account. Orders route to venues from it. ArbTaker, the high-frequency trading division of TerminalUp Inc., runs on the same API.

The API is private. Apply for access: https://terminalup.com/trading-api/apply

## FAQ

**Is Python fast enough for a sports trading bot?**
Usually. A bot mostly waits for data and for the venue's answer, and the Python documentation describes asyncio as a fit for I/O-bound network code. Speed never guarantees a fill.

**Which Python libraries does a trading bot need?**
The standard library covers the structure: asyncio for concurrency, decimal for money, sqlite3 for the journal and logging for the record. You add an HTTP client and a WebSocket client.

**How do I stop a bot from sending the same order twice?**
Give every order an id your bot creates and write it to the journal before you send. After a timeout, look the order up by that id.

**Is this the TerminalUp API?**
No. The code shows structure only. The Trading API is private and its documentation is shared with approved traders.

Last reviewed: December 17, 2026. Details about Python come from its public documentation (https://docs.python.org/3/library/) and may change. Python is a trademark of its owner. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
