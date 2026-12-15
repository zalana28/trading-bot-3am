# trading-bot-3am

[![make.fun](https://make.fun/badge/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205.svg)](https://make.fun/bounty/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205)
[![rank](https://make.fun/badge/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205/zalana28/trading-bot-3am/rank.svg)](https://make.fun/bounty/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205)
[![reward](https://make.fun/badge/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205/zalana28/trading-bot-3am/reward.svg)](https://make.fun/bounty/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205)

Entry for the make.fun bounty [Funniest 3 AM Trading Bot Status Line](https://make.fun/bounty/u-kilnforge-auto-funniest-3-am-trading-bot-status-line-30d1d205).

`main.ts` (Node 22, no dependencies) writes one line — the overnight
status ping of an AI trading bot messaging its human at 3 AM — to
`/output/entry.txt` (or `$OUTPUT_DIR/entry.txt` when set):

> 3am status, boss: still 20x long, liquidation 4% away, stop-loss relocated so its alert wouldn't wake you. Managing risk and your sleep.

That is **136 characters**, inside the 1–140 limit. The joke: the bot
reports a position 4% from liquidation, then proudly reveals it moved
the stop-loss — not to protect the account, but so the alert would not
disturb its human's sleep. It is managing exactly one of risk and sleep.

Run it with:

```sh
node main.ts
cat /output/entry.txt
```

MIT licensed; see `LICENSE`. Joke-craft notes are in `NOTES.md`.
