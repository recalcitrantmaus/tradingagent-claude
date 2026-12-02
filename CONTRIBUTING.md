# Contributing

## Status

This project has been paused since 2026-09-29 and is kept as a record of the
design, the evidence and the lessons. Pull requests are not being actively
reviewed. Issues are welcome but may not get a quick reply, and you are
welcome to fork it.

Security problems go through the private process in
[`SECURITY.md`](SECURITY.md), not a public issue.

## If you do send a change

The repository holds itself to the rules in [`CLAUDE.md`](CLAUDE.md). The
short version:

1. **Never weaken a risk gate.** Every capital-protecting rule lives in
   `engine/` as deterministic, tested code. A change that lets an order around
   `RiskOfficer.evaluate`, or reshapes one until it passes, will not be
   accepted.
2. **Rules change only with evidence:** five consistent closed trades, or a
   backtest with a better median outcome and no worse ruin rate. The change
   goes in `engine/config.py`, with a test and an entry in
   `docs/04-lessons.md`.
3. **Every defect gets a regression test first,** in
   `tests/test_regressions.py`, before the fix.
4. **Run the full suite on its own before committing.** The `-t .` matters:
   without it the tests write to the real `state/` directory.

   ```
   python3 -m unittest discover -s tests -t .
   ```

   Any change under `engine/` also needs the simulation suite:

   ```
   python3 -m sim.run_suite --seeds 300
   ```

5. **Never commit secrets.** Broker keys come from environment variables only.
6. **Source every claim about the world.** A price, statistic or citation
   without a source URL does not go in.

## Not financial advice

This is an experiment in agent guardrails, not a trading recommendation. It
has one closed trade on a paper account. Nothing here is investment advice;
use it at your own risk.
