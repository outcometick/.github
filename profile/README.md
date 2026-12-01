<div align="center">

# outcometick

**Historical tick-level data and a hosted backtester for Polymarket and Predict.fun crypto Up/Down markets.**

[Website](https://outcometick.com) · [Docs](https://outcometick.com/docs) · [Backtest](https://outcometick.com/backtest) · [中文](https://outcometick.com/zh) · [Discord](https://discord.gg/ZDMqkptwm5) · [X](https://x.com/outcometick)

</div>

## What we archive

- **Settlement feeds** — the Chainlink price streams these markets resolve against, with each market's strike and settled outcome, so you can recompute wins and losses yourself.
- **Order books** — full-depth snapshots plus incremental updates, and a separate top-of-book stream.
- **Trade prints** — Polymarket only.
- **OHLC candles** — 1 second to 1 month, derived from the settlement feed.

Continuous since 2026-06-08 (Polymarket) and 2026-06-13 (Predict.fun). Downloadable through a self-serve API — pricing and live coverage at [outcometick.com](https://outcometick.com).

## Try it free

| | |
|---|---|
| Polymarket sample day | [polymarket-tick-data-samples](https://github.com/outcometick/polymarket-tick-data-samples) |
| Predict.fun sample day | [predict.fun-data-samples](https://github.com/outcometick/predict.fun-data-samples) |
| Smart-money trade history (preview) | [polymarket-smart-money-data-samples](https://github.com/outcometick/polymarket-smart-money-data-samples) |
| Reversal stats, updated daily | [polymarket-reversal-stats](https://github.com/outcometick/polymarket-reversal-stats) · [predict-fun-reversal-stats](https://github.com/outcometick/predict-fun-reversal-stats) |

## Build and backtest

```bash
pip install outcometick      # Python SDK
npm i -g outcometick         # JS/TS SDK + the `ot` CLI
```

- [polymarket-backtest](https://github.com/outcometick/polymarket-backtest) / [polymarket-backtest-js](https://github.com/outcometick/polymarket-backtest-js) — open-source tick-level backtesters: fills against the recorded order book, venue taker fees.
- [polymarket-strategy-templates](https://github.com/outcometick/polymarket-strategy-templates) — starter strategies in Python and Node.js.
- [claude-plugin](https://github.com/outcometick/claude-plugin) — data and backtests from Claude Code over remote MCP.
- Hosted runner: submit a strategy and it replays inside a network-less sandbox; you're only charged for runs that produce a report. → [outcometick.com/backtest](https://outcometick.com/backtest)

---

<sub>Questions: support@outcometick.com · Partner product: [PMWallets](https://pmwallets.com)</sub>
