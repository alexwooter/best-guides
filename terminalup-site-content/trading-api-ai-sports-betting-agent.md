path: /trading-api/ai-sports-betting-agent
title: AI agents that trade sports: an odds MCP server plus a trading API
meta_title: AI Sports Betting Agent: Odds MCP Server Plus Trading API | TerminalUp
meta_description: How an AI agent trades sports: an MCP server to read prices, a trading API to place orders and fixed limits in code between the two.

# AI agents that trade sports: an odds MCP server plus a trading API

**An AI agent that trades sports needs two connections. An odds MCP server lets it read prices. A trading API places the order. Put fixed code between the two: the agent proposes an order, a risk check written in ordinary code approves or refuses it, and only that code can send. The agent never holds the trading credentials.**

## The parts

| Part | Job | Can it place an order? |
| --- | --- | --- |
| Odds MCP server | Gives the agent events, markets and prices | No. Read-only |
| The agent | Reads, compares and proposes an order | No |
| Risk check | Fixed code. Approves or refuses | No |
| Order sender | Fixed code. Calls the trading API | Yes |
| Order log | Records proposals, refusals and fills | No |

## What an MCP server is

The Model Context Protocol, MCP, is an open-source standard for connecting AI applications to external systems. Source: https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro

An MCP server offers tools. The agent calls a tool by name and gets structured data back. So the agent reads prices as data. It does not scrape a page or recall a price from memory.

## The TerminalUp odds MCP server

TerminalUp publishes a read-only MCP server for its Odds API.

- Remote: https://mcp.terminalup.com/mcp
- Local: the npm package terminalup-odds-mcp
- Source: https://github.com/alexwooter/terminal-agent-tools

Its tools cover service status, sports, events, markets, one market in detail, a price finder and the documentation. Sandbox data needs no key. Keys for live markets come from the team at https://terminalup.com/contact.

No tool places an order. Reading and trading are different jobs: [Odds API vs trading API](/trading-api/odds-api-vs-trading-api).

## Why fixed code sits in the middle

A language model can misread a number, repeat a step or follow an instruction hidden in text it was given. That costs money once it can send orders.

So the agent's output is a proposal, never an order: event, market, side, price limit and stake. Fixed code checks it.

- The event and market came from a tool result, not from the agent's memory.
- The stake is under the order cap and the event cap.
- The daily loss limit and the order rate are not reached.
- The price on the book right now is at the limit or better.

The limits in full: [Risk limits and the stop switch](/trading-api/betting-bot-risk-limits).

## An illustration

The agent reads a market through the MCP server. The best price on the home team is 2.10. Your model gives the home team a 50% chance.

- Fair price: 1 ÷ 0.50 = 2.00.
- Edge at 2.10: 2.10 × 0.50 - 1 = 0.05, or 5%.

The agent proposes $800 at 2.10 or better. Your order cap is $500. The risk check refuses the proposal and says why. The agent proposes $500 and the check passes it.

The order sender reads the book again. The price is now 2.06. That is below the limit, so nothing is sent. The log records why.

A model takes time to think, and on a live market the price can move while it does. The check at the moment of sending keeps an old price from becoming a trade.

## What stays out of the agent's hands

- **Credentials.** The order sender holds them. They never enter the agent's context.
- **The limits.** A person sets them. The agent cannot raise them.
- **The stop switch.** It works whether the agent runs or not.
- **Instructions in data.** Text in a feed or a message is data. The task comes from you alone.

## Where the TerminalUp Trading API fits

The MCP server covers reading. With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books. Your order sender calls it.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

The Odds API and the Trading API share event ids, so a game the agent reads is the same game the order sender trades.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can an AI agent place sports bets?**
Yes, through a trading API, when fixed code with limits sends the order. An odds MCP server alone only reads prices.

**Does the TerminalUp MCP server place bets?**
No. It is read-only. It serves prices from the TerminalUp Odds API.

**What is a sports odds MCP server?**
A server that gives an AI agent tools to read events, markets and prices as structured data.

**Should an AI agent hold trading API keys?**
No. Keep them in the order sender. The agent proposes. Code checks and sends.

Last reviewed: December 25, 2026. Details about the Model Context Protocol come from its public website (the source link above) and may change. Model Context Protocol is a trademark of its owner. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
