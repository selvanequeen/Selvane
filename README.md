<div align="center">
<img src="https://pbs.twimg.com/profile_banners/2019039685042192384/1798660846/1500x500" alt="Selvane on Base" width="100%">
Selvane
Every signal on Base, in one ledger.
Launch radar · Wallet watch · Contract verify · Liquidity depth
[!Website](https://selvanebase.vercel.app)
[!X](https://x.com/selvaneonbase)
[!Chain](https://www.base.org)
[!Ticker](#token)
</div>

What is Selvane?
Base moves fast. New pools, smart wallets, liquidity pulls — by the time a
signal reaches a group chat, the move is already over.
Selvane is a signal-ledger desk for Base. It watches the chain, scores
what it sees, and files every event into one of four desks. Noise is dropped.
Signal is kept, with the receipts linked.
Desk
What it watches
Open
🚀 Launch Radar
New contracts and pools, four-gate check before they reach the ledger
Website
👛 Wallet Watch
Smart wallets and deployers, size moves flagged as they happen
Website
🛡️ Contract Verify
Ownership, taxes, mint rights, holder spread — one read
Website
🌊 Liquidity Depth
Pool depth, LP lock/burn, realistic exit size and slippage
Website
The app
The live desk runs at https://selvanebase.vercel.app — one page, four desks, no signup:
Signal feed — the ledger, newest first
Alerts — your thresholds, your rules
Ledger terminal — type help, status, desks, token, x
Quick links — BaseScan, DexScreener, Uniswap, Base
Try it: paste any Base contract into the
verifier and get BaseScan, DexScreener and Uniswap links
generated instantly. No wallet connection, nothing to sign.
How it works
Listen — Base blocks: deploys, pool creations, large transfers, liquidity events.
Score — every event is graded and filed into its desk. Noise is dropped.
Alert — only what clears your thresholds reaches you. The rest waits in the ledger.
Full write-up: docs/how-it-works.md
Token


Name
Selvane
Ticker
$SELVANE
Chain
Base
Contract
At launch — announced first on @selvaneonbase
Website
https://selvanebase.vercel.app
⚠️ The contract address is published only on the official X account and
this repository. Anything else claiming to be $SELVANE before that
announcement is not us. Verify before you trade — that is literally what
this project is for.
Roadmap
Signal desks live on the website
Contract verifier + wallet watchlist
$SELVANE launch on Base
Live on-chain feed wired into the desks
Daily ledger recap on X
Holder-spread tracking
More chains, same ledger
Detail: ROADMAP.md
Repository map
selvane/
├── index.html              # the whole website — one file, no build step
├── how-it-works.md         # listen → score → alert
├── launch-radar.md         # the four gates
├── wallet-watch.md         # tracking wallets that matter
├── contract-verify.md      # reading a contract in one pass
├── liquidity-depth.md      # know your exit before you enter
├── faq.md
├── ROADMAP.md
├── CHANGELOG.md
└── CONTRIBUTING.md
Run it locally
No build step, no dependencies. Clone and open:
git clone https://github.com/0xmario2/selvane.git
cd selvane
open index.html        # or: python3 -m http.server 8000
Links
🌐 Website — https://selvanebase.vercel.app
𝕏 X — @selvaneonbase
🔍 BaseScan — basescan.org
📈 DexScreener — dexscreener.com/base
🦄 Uniswap on Base — app.uniswap.org
🔵 Base — base.org

<div align="center">
<img src="https://pbs.twimg.com/profile_images/2138364676375506944/4ns_LUxn_400x400.png" alt="Selvane logo" width="90">
Selvane — every signal on Base, in one ledger.
</div>
