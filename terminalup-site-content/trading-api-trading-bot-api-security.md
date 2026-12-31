path: /trading-api/trading-bot-api-security
title: API security for trading bots: keys, wallets and logs
meta_title: Trading Bot API Security: Keys, Wallets and Logs | TerminalUp
meta_description: How a trading bot should store API keys and wallet keys, limit what each key can do, keep secrets out of logs and act when a key leaks.

# API security for trading bots: keys, wallets and logs

**A trading bot's keys can place orders and move money, so guard them like money. Keep API keys and wallet keys out of the code and out of the logs. Give each key the least access that does its job. Be able to revoke and replace any key in minutes, and practice it.**

## What to protect

| Secret | What a thief can do with it | Where it belongs |
| --- | --- | --- |
| API key and secret | Place and cancel orders as you | A secret store, never the code |
| Wallet private key | Sign orders and move the wallet's funds | A wallet used only for trading |
| Log files | Read your positions and your strategy | Storage with its own access control |

## Keys

- **Out of the code.** A key in a repository is shared with everyone who can read it.
- **One key per bot and per environment.** Revoking one then stops one thing.
- **Least access.** Where the venue offers a read-only key, monitoring uses it. Only the order sender holds a key that trades.
- **An address list.** Where the venue offers one, accept the key from your servers only.

## Wallets

On venues that settle on a blockchain, a wallet key signs orders. Whoever holds it controls everything in the wallet, and it cannot be changed like a password. If it leaks, move the funds to a new wallet.

- Use a wallet that exists only for the bot, and keep in it only what the bot needs.
- Never type a recovery phrase into a server, a chat or a ticket.

An illustration. A bot needs $4,000 for a day of trading. Its wallet holds $20,000. A stolen key reaches all of it: 20,000 ÷ 4,000 = 5 times what the strategy needs.

Your bot's own limits do not help here. A thief with the key skips your risk check: [Risk limits and the stop switch](/trading-api/betting-bot-risk-limits).

## How three venues describe their credentials

| Venue | What its public documentation says | Source |
| --- | --- | --- |
| Kalshi | An API key is a key ID and a private key. Kalshi does not store the private key, and it cannot be retrieved once the page is closed. Each key carries a list of scopes. | https://docs.kalshi.com/getting_started/api_keys |
| Polymarket | Two levels. The wallet signs a message to create or derive API credentials. Requests are then signed with those credentials. An order also needs a wallet signature. | https://docs.polymarket.com/api-reference/authentication |
| Betfair Exchange | The login for bots requires a self-signed certificate that you create and attach to your account. The key file should be protected and not shared. | https://betfair-developer-docs.atlassian.net/wiki/x/cywp |

## Logs

Log enough to rebuild any order. Log nothing that could send one.

| Log | Never log |
| --- | --- |
| Order id, market id, side, size, price | API secrets and private keys |
| Time sent and time answered | Session tokens |
| The venue's answer and every fill | Signatures and full request headers |
| Which key id sent the order | Recovery phrases |

Strip secrets in one place, before a line is written.

## When a key leaks

1. **Stop the bot.** Pull the stop switch.
2. **Revoke the key at the venue.** Do not wait to learn how it leaked.
3. **Cancel open orders and check positions.** See [Reconciling positions across venues](/trading-api/reconciling-positions-across-venues).
4. **Issue a new key.** Then find the leak and close it.

Time this in testing.

## Where the TerminalUp Trading API fits

With the TerminalUp Trading API, code reads live order books and places orders across sportsbooks, betting exchanges and prediction markets.

- REST for orders and account data. WebSocket for live order books.
- One integration and one account, in place of one at every venue. Fewer places hold a secret.
- 0.5% commission on trades. No subscription.

Approved traders get the documentation and credentials during onboarding. This page does not describe how the API authenticates.

You fund one TerminalUp account. Orders route to venues from it. The venue directory is at https://terminalup.com/partners. Product eligibility and legal availability vary and are confirmed during onboarding.

The API is private and by application: https://terminalup.com/trading-api/apply

## FAQ

**Where should a trading bot store its API keys?**
In a secret store or the machine's environment. Never in the code.

**Should a bot's key be able to withdraw money?**
No. Where the venue lets you choose, the bot's key trades and does nothing else.

**What should a trading bot never write to its logs?**
API secrets, private keys, session tokens, signatures and recovery phrases.

**How often should a bot's API keys be rotated?**
On a schedule, and at once when a person leaves or a leak is suspected.

Last reviewed: December 31, 2026. Details about Kalshi, Polymarket and Betfair Exchange come from their public websites (the source links above) and may change. Kalshi, Polymarket and Betfair are trademarks of their owners. TerminalUp does not operate any of these venues. The amounts in the example are made up, not results. Corrections: win@terminalup.com.

More on the Trading API: https://terminalup.com/trading-api
