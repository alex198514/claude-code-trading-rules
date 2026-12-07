# Claude Code rules for honest trading-bot backtests

I can't code. Claude Code built my trading bot. The hardest part was not the code, it was not fooling myself with a backtest.

This repo is free. It has two files:

- `CLAUDE.md`: 8 rules Claude Code reads at the start of every session. Put it in the root of your bot repository.
- `PROMPTS.md`: 6 prompts I paste into Claude Code: understand the code, test an idea, read the report, audit the backtest for look-ahead and survivorship bias, check paper vs backtest, decide after paper.

## What happened when I followed these rules

My best idea (weekly funding carry on Binance futures) looked good on one test year: +32.5% on the top 50 coins, BTC was -29.6% over the same 12 months.
I moved the test year forward by one month. It dropped to +11.2% on the top 50, and the top 30 version failed the pass rule (Sharpe 0.32).
Same code, same rules. That is why rule 1 exists: the pass rule is written before the test.

## The full kit

The files referenced in CLAUDE.md (config.py, the backtest engine, data download with delisted coins, paper trading, paper vs backtest reconciliation, free GitHub Actions workflows) are in the kit:

https://lotdog.gumroad.com/l/kdwql

No API keys, no order placement, public data only. Not financial advice.

Follow the build: https://x.com/meller_ai
