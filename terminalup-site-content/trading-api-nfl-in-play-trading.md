path: /trading-api/nfl-in-play-trading
title: NFL in-play trading through an API
meta_title: NFL In-Play Trading Through an API: Live Markets From Code | TerminalUp
meta_description: NFL live markets move one play at a time. How the clock, scores and replay reviews shape in-play prices, and the rules a bot needs to trade them.

# NFL in-play trading through an API

**NFL in-play trading through an API means code reads live prices and places orders while the game is on. Football is played one play at a time, so the market moves in steps: it pauses around a play, reprices and reopens. A bot has to follow the state of the game, put a price limit on every order and treat a score as provisional until play resumes.**

## The NFL's rules, read as a trading schedule

| Rule | What the NFL says | What it means for a bot |
| --- | --- | --- |
| Play clock | 40 seconds from the end of the previous play. 25 seconds after certain official stoppages. | The window between plays is short. |
| Timeouts | Three for each team in each half. | A longer window with the game state fixed. |
| Two-minute warning | An automatic official timeout in the second and fourth quarters. | A break you can plan for. |
| Scoring | Touchdown 6, field goal 3, safety 2, extra point 1, two-point conversion 2. | Points arrive in lumps, so prices jump. |
| Replay | Replay officials confirm every play that ends in a score, and turnovers. | A score can be reversed after the price has moved. |
| Overtime | Both teams get a possession. The regular-season period is 10 minutes. | The first score does not have to end the game. |

Sources: https://operations.nfl.com/rules-officiating/nfl-football-basics/football-terms, https://operations.nfl.com/rules-officiating/instant-replay/replay-officials and https://operations.nfl.com/rules-officiating/featured-rules

## How the market moves

| Game state | The book | The bot |
| --- | --- | --- |
| Between plays | Open. Prices hold for a few seconds. | Sends orders, each with a limit price. |
| Ball in play | Many venues pause the market or hold new orders. | Sends nothing. |
| Play is over | Reopens at a new price. | Works out its fair price again. |
| Score or turnover | A longer pause, then a large jump. | Waits until the play stands. |

See also [Live betting through an API](/trading-api/live-betting-api).

## Prices move in steps

A touchdown with the extra point is 7 points. A field goal is 3. A spread of -2.5 and a spread of -3.5 sit on either side of a field goal, so the half point between them is not an ordinary half point. Bettors call 3 and 7 key numbers.

For code this means: price each line on its own. Do not slide a price along the lines in equal steps.

## An illustration: one touchdown

You hold $1,000 on the home team at 2.00. Home scores. The home price drops to 1.50 and the away price rises to 2.90.

- Implied probability before: 1 ÷ 2.00 = 50%. After: 1 ÷ 1.50 = 66.7%.
- Hedge stake on the away team: 1,000 × 2.00 ÷ 2.90 = $689.66.
- Total staked: 1,000 + 689.66 = $1,689.66.
- Return if home wins: $2,000. If away wins: 689.66 × 2.90 = $2,000.01.
- Result either way: about $310.

The formulas are in [Hedging a position through an API](/trading-api/hedging-a-position).

Now the touchdown is overturned on review. The price returns toward 2.00. The hedge is a new position on the away team, taken at a price that no longer exists.

## Rules for an NFL bot

1. **Trade a state, not a clock.** Send orders only in the game states you chose in advance.
2. **Put a limit price on every order.**
3. **Clear the book before the snap.** An order resting at the old price is taken by whoever sees the score first.
4. **Treat scores and turnovers as provisional.** Act when play resumes.
5. **Read the overtime rule.** Venues differ on whether overtime counts. Two markets that settle differently are not the same market.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. In-play coverage follows the venues in the directory at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can you trade NFL games in play through an API?**
Yes, with a trading API that covers in-play markets, a funded account and a price stream.

**Why do NFL live markets keep suspending?**
A price is good for one game state. A play changes the state, so many venues pause the market until it is over.

**What are key numbers in the NFL?**
3 and 7, the points for a field goal and for a touchdown with the extra point.

**Should a bot act the moment a touchdown is scored?**
Not on the score alone. Replay officials confirm every scoring play, and a score can be reversed.

Last reviewed: December 26, 2026. Details about the NFL come from its public website and may change. NFL is a trademark of its owner. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
