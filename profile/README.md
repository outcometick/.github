<div align="center">

# outcometick

**Historical tick-level data, a live WebSocket stream and a hosted backtester for crypto prediction markets on Polymarket, Predict.fun and Kalshi.**

[Website](https://outcometick.com) · [Docs](https://outcometick.com/docs) · [Live stream](https://outcometick.com/live) · [Backtest](https://outcometick.com/backtest) · [中文](https://outcometick.com/zh) · [Discord](https://discord.gg/ZDMqkptwm5) · [X](https://x.com/outcometick)

</div>

## What we archive

- **Settlement feeds** — the Chainlink price streams Polymarket and Predict.fun Up/Down markets resolve against, and the CF Benchmarks index Kalshi settles on, with each market's strike and settled outcome, so you can recompute wins and losses yourself.
- **Order books** — full-depth snapshots plus incremental updates, and a separate top-of-book stream.
- **Trade prints** — Polymarket, Kalshi, and Predict.fun from 2026-12-02.
- **OHLC candles** — derived from the settlement feed (a price feed, so no volume).

Continuous since 2026-06-08 (Polymarket), 2026-06-13 (Predict.fun) and 2026-12-09 (Kalshi, 15-minute Up/Down markets). Downloadable through a self-serve API — pricing and live coverage at [outcometick.com](https://outcometick.com).

## Live stream

The same data as it happens, over WebSocket: order books, best bid and ask, trades and the price each market settles on. Available for **Polymarket** and **Predict.fun**; Kalshi is not streamed yet. It is a separate product from the archive, with a key of its own per venue. → [outcometick.com/live](https://outcometick.com/live) · [protocol](https://outcometick.com/docs/live)

## Try it free

| | |
|---|---|
| Polymarket sample day | [polymarket-data-samples](https://github.com/outcometick/polymarket-data-samples) |
| Predict.fun sample day | [predict.fun-data-samples](https://github.com/outcometick/predict.fun-data-samples) |
| Kalshi sample day | [kalshi-data-samples](https://github.com/outcometick/kalshi-data-samples) |
| Live stream: recorded WebSocket messages and example clients | [live-stream-samples](https://github.com/outcometick/live-stream-samples) |
| Smart-money trade history (preview) | [polymarket-smart-money-data-samples](https://github.com/outcometick/polymarket-smart-money-data-samples) |
| Reversal stats, updated daily | [polymarket-reversal-stats](https://github.com/outcometick/polymarket-reversal-stats) · [predict-fun-reversal-stats](https://github.com/outcometick/predict-fun-reversal-stats) · [kalshi-reversal-stats](https://github.com/outcometick/kalshi-reversal-stats) |

## Build and backtest

```bash
pip install outcometick      # Python SDK
npm i -g outcometick         # JS/TS SDK + the `ot` CLI
```

Both SDKs include the live-stream client: `outcometick/live` on npm, `outcometick.live` on PyPI (`pip install "outcometick[live]"`).

- [polymarket-backtest](https://github.com/outcometick/polymarket-backtest) / [polymarket-backtest-js](https://github.com/outcometick/polymarket-backtest-js) — open-source tick-level backtesters: fills against the recorded order book, venue taker fees.
- [polymarket-strategy-templates](https://github.com/outcometick/polymarket-strategy-templates) — starter strategies in Python and Node.js.
- [claude-plugin](https://github.com/outcometick/claude-plugin) — data and backtests from Claude Code over remote MCP.
- Hosted runner (Polymarket and Predict.fun): submit a strategy and it replays inside a network-less sandbox; you're only charged for runs that produce a report. → [outcometick.com/backtest](https://outcometick.com/backtest)

---

<sub>Questions: support@outcometick.com · Partner product: [PMWallets](https://pmwallets.com)</sub>
