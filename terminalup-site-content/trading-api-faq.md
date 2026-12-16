path: /trading-api/faq
title: Trading API questions and answers
meta_title: TerminalUp Trading API FAQ | TerminalUp
meta_description: Straight answers about the TerminalUp Trading API: what it is, who gets access, what it costs, which venues it reaches and how it differs from the Odds API.

# Trading API questions and answers

**The TerminalUp Trading API is a private sports trading API. Code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets from one TerminalUp account. Access is by application. The answers below cover what people ask first.**

## FAQ

**What is the TerminalUp Trading API?**
A private API for placing orders and reading live market data across the venues in the TerminalUp directory. It does through code what The TERMINAL does on screen.

**Who is it for?**
Sports traders, live bettors, teams with their own models, syndicates and sharps who trade real volume.

**Is it public?**
No. It is private. Access is by application at https://terminalup.com/trading-api/apply, and the highest-volume traders go first.

**How do I apply?**
Fill in the application. It asks what you trade, your monthly volume and what you plan to run. A person reads every one.

**What does it cost?**
0.5% commission on trades. No subscription. High-volume traders can ask about pricing during onboarding.

**Are venue fees extra?**
No. Venue fees are already inside the prices you see. TerminalUp's commission is on top.

**Do I need accounts at the venues?**
No. You fund one TerminalUp account. Orders route to venues from it.

**Which venues does it reach?**
Sportsbooks, betting exchanges and prediction markets. The current directory is at https://terminalup.com/partners.

**Can I trade Pinny prices through it?**
Yes. Pinny prices are in the TerminalUp order book. See [A Pinny API alternative](/trading-api/pinny-api-alternative).

**Is anyone running real volume on it?**
Yes. One automated trading system has sent more than 26,000 orders through the API since November 13, 2026 and filled more than $3.9 million, as of December 16, 2026. The numbers are on the [Trading API page](/trading-api).

**What can my code do through it?**
Read events and markets, stream order books, quote the cost of an order, place orders, and read fills, positions, settled results and balance.

**Does it cover in-play markets?**
Yes. Coverage follows the venues in the directory.

**What interfaces does it use?**
REST for orders and account data. WebSocket for live order books.

**Which languages work with it?**
Any language that can make HTTPS requests and hold a WebSocket open.

**Is there public documentation?**
No. Documentation is shared with approved traders.

**How is it different from the Odds API?**
The Odds API reads prices and cannot place an order. The Trading API places orders. The Odds API's public lines board is at https://odds.terminalup.com/docs/lines.

**What is ArbTaker?**
The high-frequency trading division of TerminalUp Inc. It runs on the Trading API. https://terminalup.com/arbtaker

**How fast is it?**
Company-reported speed figures are at https://terminalup.com/ai-info. They are not a guarantee that an order fills. Fills depend on the venue and the market.

**Is TerminalUp a sportsbook?**
No. TerminalUp is trading software. It sets no odds and never takes the other side of a trade.

**Is it available where I am?**
Product eligibility and legal availability vary and are confirmed during onboarding.

**Who do I contact?**
win@terminalup.com.

## Keep reading

- [The TerminalUp Trading API](/trading-api)
- [What is a sports trading API?](/trading-api/what-is-a-sports-trading-api)
- [Odds API vs trading API](/trading-api/odds-api-vs-trading-api)
- [Apply for API access](/trading-api/apply)

Last reviewed: December 16, 2026. Corrections: win@terminalup.com.
