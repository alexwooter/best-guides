path: /trading-api/place-bets-with-an-api
title: How to place bets with an API
meta_title: How to Place Bets With an API: A Step-by-Step Guide | TerminalUp
meta_description: The steps to place sports bets from code: get API access, find the market, read the order book, price the fees, send the order, confirm the fill and reconcile.

# How to place bets with an API

**To place a bet with an API you need three things: a venue or a cross-venue service that accepts orders from code, a funded account there, and a program that reads the order book, sends an order with a price and a size, and confirms what filled. Reading odds is the easy half. The order is the part that needs care.**

## The steps

1. **Get access to an API that accepts orders.** An odds API will not do it. You need a venue's trading API or a cross-venue trading API. Some are self-serve, some need approval and some are private.
2. **Authenticate.** Every trading API ties requests to a funded account. Keep the credentials out of your code and out of your logs.
3. **Find the market.** Look up the event, then the market inside it: moneyline, spread at a given line, total at a given line. Store the market id, not the team names.
4. **Read the order book.** The best price is only good for the size sitting behind it. Read the levels below it too.
5. **Price the fees.** Work out what the order costs with fees included. Compare that number to your fair price, not the headline odds.
6. **Send the order.** Side, size, price, and a client order id that you generate.
7. **Confirm the fill.** Read back the order. Record the filled size and the average price, not what you asked for.
8. **Reconcile.** Compare your records to the venue's position report on a schedule.

## The loop in plain code

This is an illustration of the shape. It is not the TerminalUp API reference.

```
book  = get_order_book(market_id)
price = best_price(book, side)
cost  = quote_with_fees(market_id, side, stake, price)

if edge(my_fair_price, cost) < my_minimum:
    stop

order = place_order(market_id, side, stake, price, client_id)
fill  = wait_until_final(order.id)

record(fill.size, fill.average_price, fill.fees)
```

## Five mistakes that cost money

- **Sending the same order twice.** A request times out, the program resends, and both arrive. A client order id fixes this. On a timeout, look the order up by that id before you do anything else.
- **Trusting a stale price.** A price read two seconds ago is history. Read the book again in the same moment you send the order.
- **Ignoring size.** The top of the book may hold $60. Your $5,000 order fills the rest at worse prices, or does not fill.
- **Recording the request, not the fill.** A partial fill that is booked as a full one makes every number after it wrong.
- **No stop.** Every program that places orders needs a stake cap, an exposure cap and one switch that turns it off.

## Venue API or cross-venue API

A venue API places orders on one venue. If you only ever trade one venue, use it.

If you trade the same markets on several venues, every venue adds an integration, a login, a balance and its own names for the same game. A cross-venue trading API replaces that with one of each.

The TerminalUp Trading API is the cross-venue kind. It reads live order books and places orders across the sportsbooks, betting exchanges and prediction markets in the TerminalUp directory. You fund one TerminalUp account. Orders route to venues from it. It is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can you place sports bets with an API?**
Yes, where the venue or service offers a trading API and you have a funded account with it. An odds API alone cannot place a bet.

**Is it legal to place bets with an API?**
It depends on the venue's rules and on where you are. Use the API a venue or service provides and follow its terms. Product eligibility and legal availability vary.

**Which programming language do I need?**
Any language that can make HTTPS requests and hold a WebSocket open. Python, JavaScript, Go and Rust are all common.

**What is a client order id?**
An id your program attaches to each order. If a request fails in transit you can look the order up by that id instead of sending it again.

**Do I need a WebSocket?**
For pre-game trading you can get by without one. For in-play trading you need a stream.

Last reviewed: December 16, 2026. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
