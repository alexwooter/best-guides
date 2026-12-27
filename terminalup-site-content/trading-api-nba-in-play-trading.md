path: /trading-api/nba-in-play-trading
title: NBA in-play trading through an API
meta_title: NBA In-Play Trading Through an API: Live Markets From Code | TerminalUp
meta_description: NBA live markets move every possession. How the shot clock, fouls, timeouts and replay shape in-play prices, and the rules a bot needs to trade them.

# NBA in-play trading through an API

**NBA in-play trading through an API means code reads live prices and places orders while the game is on. Basketball scores often and in small amounts, so the price moves a little on almost every possession. A bot has to track the score, the clock, the fouls and the timeouts, put a price limit on every order and do its larger trading in the stops.**

## The NBA's rules, read as a trading schedule

| Rule | What the NBA says | What it means for a bot |
| --- | --- | --- |
| Periods | Four periods of 12 minutes. Overtime periods are 5 minutes. | 48 minutes of play. |
| Shot clock | A team has 24 seconds to attempt a shot. | A possession lasts seconds, not minutes. |
| Scoring | A field goal is 2 or 3 points. A free throw is 1. | Prices move often and a little. |
| Timeouts | Seven for each team in regulation. | Stops with the game state fixed. |
| Team fouls | Four a period without additional penalty, and no more than one of them in the last two minutes. Each common foul past the limit brings two free throws. | The foul count is part of the price. |
| Late clock | The clock stops after a made field goal in the last two minutes of regulation and of overtime. | Late game time runs slower than real time. |
| Replay | Replay can check whether a made shot was a two or a three. Each team has one Coach's Challenge, and a second if the first succeeds. | A score or a call can change after the price has moved. |

Sources: https://official.nba.com/rule-no-5-scoring-and-timing/, https://official.nba.com/rule-no-7-24-second-clock/, https://official.nba.com/rule-no-12-fouls-and-penalties/, https://official.nba.com/rule-no-13-instant-replay/ and https://official.nba.com/rule-no-14-coachs-challenge/

## How the market moves

| Game state | The book | The bot |
| --- | --- | --- |
| Live play | Prices move with each possession. | Sends small orders, each with a limit price. |
| Timeout or period break | The game state is fixed for a minute or more. | Does its larger trading here. |
| Replay review | The price can swing on the ruling. | Waits for the ruling. |

See also [Live betting through an API](/trading-api/live-betting-api).

## Prices move in small steps, often

One shot is worth at most 3 points, so a lead of 3 is one possession and a lead of 4 is two, with rare exceptions.

For code this means: measure a lead in possessions and time left, not in points alone.

## An illustration: the fifth team foul

The away team has four team fouls in the period. Its next common foul sends the home team to the line for two free throws. The inputs are made up for the arithmetic.

- Your model values an ordinary home possession at 1.10 points.
- The home shooter makes 80% of his free throws. Two shots are worth 2 × 0.80 = 1.60 points.
- The difference is 1.60 - 1.10 = 0.50 points on that one possession.

The same foul is worth a different amount before and after the fourth team foul. A model has to read the foul count.

## Rules for an NBA bot

1. **Track the full state.** Score, clock, possession, team fouls and timeouts left.
2. **Put a limit price on every order.**
3. **Trade size in the stops.** A timeout or a period break fixes the state.
4. **Treat a reviewed play as provisional.** Wait for the ruling.
5. **Price the last two minutes on their own.** The clock stops after every made basket.
6. **Read the overtime rule.** Venues differ on whether overtime counts.

See also [NFL in-play trading through an API](/trading-api/nfl-in-play-trading).

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. In-play coverage follows the venues in the directory at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can you trade NBA games in play through an API?**
Yes, with a trading API that covers in-play markets, a funded account and a price stream.

**Why do NBA live prices move so often?**
A team has 24 seconds to shoot, and every basket or free throw changes the score.

**When should a bot send its larger orders?**
In a timeout or a period break. The state your model priced is still the state when the order arrives.

**Can an NBA score change after it goes on the board?**
Yes. Replay can change a three to a two, or take away a shot that left the hand late.

Last reviewed: December 27, 2026. Details about the NBA come from its public website and may change. NBA is a trademark of its owner. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
