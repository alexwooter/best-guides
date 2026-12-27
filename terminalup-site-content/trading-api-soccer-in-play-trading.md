path: /trading-api/soccer-in-play-trading
title: Soccer in-play trading through an API
meta_title: Soccer In-Play Trading Through an API: Live Markets From Code | TerminalUp
meta_description: Soccer live prices drift with the clock and jump on a goal. How added time, red cards and VAR shape in-play prices, and the rules a bot needs.

# Soccer in-play trading through an API

**Soccer in-play trading through an API means code reads live prices and places orders while the match is on. Goals are few, so between goals the price moves with the clock, and on a goal it jumps. A bot has to reprice as time passes, count added time, put a price limit on every order and treat a goal as provisional until play restarts.**

## The Laws of the Game, read as a trading schedule

| Law | What the Laws say | What it means for a bot |
| --- | --- | --- |
| Duration | Two equal halves of 45 minutes. An interval of no more than 15 minutes. | Half-time is the one long window. |
| Added time | The referee adds time in each half for time lost. The fourth official shows the minimum at the end of the half's final minute. The referee may increase it but not reduce it. | Time left is an estimate. |
| Sending-off | A player sent off after kick-off cannot be replaced. | A red card changes every price. |
| VAR | Where it is used, the video assistant referee may assist only for a clear and obvious error or a serious missed incident, on goals, penalties, red cards and mistaken identity. A review has no time limit. | A goal can be taken back after the price has moved. |
| Extra time | Where competition rules need a winner, they may use two extra periods of no more than 15 minutes each, a penalty shoot-out, or both. | Read what each market settles on. |

Sources: https://www.theifab.com/laws/latest/the-players/, https://www.theifab.com/laws/latest/the-duration-of-the-match/, https://www.theifab.com/laws/latest/determining-the-outcome-of-a-match/ and https://www.theifab.com/laws/latest/video-assistant-referee-var-protocol/

## How the market moves

| Match state | The book | The bot |
| --- | --- | --- |
| Open play | Prices drift with the clock. | Reprices on a timer. |
| Penalty or VAR check | Many venues pause the market. | Sends nothing. |
| Goal | A pause, then a large jump. | Waits for the kick-off. |

See also [Live betting through an API](/trading-api/live-betting-api).

## The price moves when nothing happens

A match result market has three outcomes: home, draw and away. [Implied probability and no-vig price, in code](/trading-api/implied-probability-no-vig) turns three prices into fair probabilities.

Every minute without a goal makes the current score more likely to be the final score. While the score is level, the draw price shortens. While one team leads, its price shortens.

For code: reprice on a timer, not only on events.

## An illustration: fifteen quiet minutes

A model expects 2.7 goals over 90 minutes at a steady rate. The chance of no more goals is e^(-g), where g is the goals expected in the time left. The inputs are made up for the arithmetic.

- 30 minutes left: g = 2.7 × 30 ÷ 90 = 0.90. Chance: e^(-0.90) = 40.7%. Fair price: 1 ÷ 0.407 = 2.46.
- 15 minutes left: g = 2.7 × 15 ÷ 90 = 0.45. Chance: e^(-0.45) = 63.8%. Fair price: 1 ÷ 0.638 = 1.57.
- 15 minutes plus 5 of added time: g = 2.7 × 20 ÷ 90 = 0.60. Chance: e^(-0.60) = 54.9%. Fair price: 1 ÷ 0.549 = 1.82.

No goal was scored and the fair price went from 2.46 to 1.57. A bot that leaves out added time quotes 1.57 where its own model says 1.82.

## Rules for a soccer bot

1. **Reprice on a timer.**
2. **Put a limit price on every order.**
3. **Count added time.** The number shown is a minimum.
4. **Treat a goal as provisional.** Act after the kick-off.
5. **Reprice on a red card.** The team plays on a player short.
6. **Read the settlement rule.** Venues differ on whether extra time and penalties count.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One market id per market across venues.
- Venue fees are already inside the prices.
- 0.5% commission on trades. No subscription.

You fund one TerminalUp account. Orders route to venues from it. In-play coverage follows the venues in the directory at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Can you trade soccer matches in play through an API?**
Yes, with a trading API that covers in-play markets, a funded account and a price stream.

**Why does a soccer live price move when nothing happens?**
Each minute without a goal makes the current score more likely to stand.

**Should a bot act the moment a goal is scored?**
Not on the goal alone. Where VAR is in use, a goal can be reviewed and disallowed.

**Does extra time count in soccer live markets?**
It depends on the venue and the market. Some settle at the end of the second half, added time included. Others include extra time and penalties.

Last reviewed: December 27, 2026. Details about The IFAB's Laws of the Game come from its public website and may change. IFAB is a trademark of its owner. Examples are arithmetic illustrations, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
