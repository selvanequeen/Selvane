# How Selvane works

Selvane is built around one idea: **a ledger, not a feed.** Feeds bury you.
A ledger files things where they belong and lets you read what matters.

## 1. Listen

Base produces a block roughly every two seconds. Inside those blocks are the
events that move markets:

- contract deployments
- pool creations and first liquidity
- large transfers from tracked wallets
- liquidity adds and pulls

Selvane listens for all of them, as they happen.

## 2. Score

Raw events are noise. Each one is scored and filed into a desk:

| Event | Desk |
|---|---|
| New contract / pool | [Launch Radar](launch-radar.md) |
| Tracked wallet moves size | [Wallet Watch](wallet-watch.md) |
| Ownership / tax / holder change | [Contract Verify](contract-verify.md) |
| Pool depth / LP change | [Liquidity Depth](liquidity-depth.md) |

Events that score below the line are dropped. What survives is signal.

## 3. Alert

Your thresholds decide what reaches you. Everything else waits quietly in
the ledger — searchable, timestamped, with links to the transaction.

## Try it now

The desks are live at [https://selvanebase.vercel.app](https://selvanebase.vercel.app). The verifier and watchlist work
today with any Base address; the feed fills in as the on-chain listener
rolls out. See the [roadmap](../ROADMAP.md).
