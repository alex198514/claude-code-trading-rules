# Prompts for Claude Code

Open this repository in Claude Code and paste these as they are. Change only the part in [brackets].

## 1. First run: understand the kit
```
Read CLAUDE.md, config.py, research/backtest.py and live/paper.py. Explain to me in plain words, like I have never
coded: what each file does, what runs on GitHub Actions and when, and what I need to set up. Don't change anything.
```

## 2. Test a new idea
```
I want to test this idea: [describe it in one or two sentences, e.g. "short the coins that rose the most last week,
long the ones that fell the most"]. Add it to STRATEGIES in research/backtest.py as a score function with 3 parameter
sets at most. Follow CLAUDE.md: don't touch the pass rule, pick on train only. Tell me what you added before I run it.
```

## 3. Read the report
```
Read research/report.md. For each strategy tell me: did it pass, how it did on train vs test, what happens at 2x costs,
and how it compares to BTC buy & hold. If anything looks too good to be true, say what could be wrong.
```

## 4. Look for mistakes that make a backtest lie
```
Audit research/backtest.py for look-ahead bias (using data from the future), survivorship bias, missing costs,
wrong funding sign and off-by-one errors in the rebalance day. Show me each issue with the line and how to fix it.
Don't change the strategy rules.
```

## 5. Read the paper vs backtest reconciliation
```
Read data/recon.md and the last week in data/recon.csv. In plain words: is paper trading matching the backtest?
Where is the difference biggest: entry price, exit price, fees or funding? Which coins cost the most?
```

## 6. Decide after the observation period
```
The paper has run [N] weeks. Check the pass rule in config.py (PASS_WEEKS, PASS_WORST_WEEK) against data/paper.md
and the gaps in data/recon.md. Give me a yes/no on whether the strategy passed and why. Don't recommend real money:
that decision is mine.
```
