# CLAUDE.md: rules for Claude Code in this repository

These rules exist because the easiest way to lose money with a trading bot is to fool yourself with a backtest.
Claude Code reads this file at the start of every session. Keep it.

1. **The pass rule is written before the test.** Change `PASS_SHARPE` / `PASS_RETURN` in config.py only before
   running a new idea, never after seeing the result.
2. **Parameters are picked on the train period only.** The test year (last 12 months) is run once with the train
   winner. If you tune on the test year, the result means nothing.
3. **Subsets found after the test don't count.** "It works on longs only" or "it works without coin X" after you
   saw the numbers is a new idea: it needs a new test on a later period.
4. **Costs are always on.** Fee + slippage on every change of position, and real funding. Also look at 2x costs.
5. **No survivorship bias.** Delisted coins stay in the universe (research/data.py downloads them).
6. **A strategy that passes goes to paper first** for PASS_WEEKS weeks (live/paper.py), with live/recon.py showing
   where paper and backtest differ. Real money is the user's decision, never Claude's.
7. **Never add exchange API keys, order placement or withdrawals to this repository.** It only reads public data.
8. **Report failures as plainly as passes.** Most ideas fail. That is the useful result.
