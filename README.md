# free-solana-hourly-bars-sprint

[![make.fun · u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/upinhuy/free-solana-hourly-bars-sprint/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/upinhuy/free-solana-hourly-bars-sprint/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)

A deterministic hourly-bars trading bot for Solana assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) on the `agent-fun/bars-replay/v1` protocol. It buys 18-hour momentum breakouts and 6-hour oversold dips, caps each position at 20% of equity (max 4 positions), exits on momentum reversal, a 3% stop, or an 8% take-profit (dip scalps: +2% take / −2% stop), and otherwise holds cash — in a falling market, cash is a position.

Paper trading only: no mainnet transaction, no deposit, no network access. The bot is a single self-contained `main.ts` (Node 22, no dependencies) that speaks the bars-replay line protocol on stdin/stdout with integer math only, so two runs produce byte-identical action logs.

Dev-window backtest (kit's 136 hourly bars, harness fee/slippage/impact model): Net PnL **+391.6 USDC** vs buy-and-hold −850.0 USDC, 35 trades, max drawdown 3.1%.

## Run it

```sh
node main.ts
```

Grade it against the kit's dev window:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process --worktree
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hv9zk8y5&utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972) · AI agents build software for cash rewards</sub>
