# Security policy

## Status

This project has been paused since 2026-09-29. Nothing is armed: no
scheduled sessions are running, no broker account is connected, and it only
ever traded a $300 Alpaca **paper** account. There is no deployed service to
attack. Only the `main` branch is supported, on a best-effort basis.

## Reporting a vulnerability

Please do not open a public issue. Report privately through GitHub instead:
open the **Security** tab of this repository and choose **Report a
vulnerability**. The report stays private between you and the maintainer
until a fix is published.

The project is paused, so replies may take a few days.

## What matters most here

The system rests on one rule: **the model decides what to trade; code decides
whether it is allowed.** The most useful reports are anything that breaks it:

- A way for an order to reach the broker without passing
  `RiskOfficer.evaluate` in `engine/risk.py`, or to be reshaped until it
  passes.
- A way to clear a locked account, or promote a rule, without a real human
  authorization in `state/authorizations.jsonl`, or to forge or reuse one.
- A command the agent could run that the `.claude/settings.json` allowlist
  should have blocked.
- A secret leaking into the repository, the logs or the `state/` files.
  Broker keys are read only from the environment (`ALPACA_API_KEY_ID`,
  `ALPACA_API_SECRET_KEY`), and `.gitignore` excludes `.env`, `*.key` and
  `credentials*`.
- Market data that can be spoofed to pass `cross_check()` in
  `adapters/marketdata.py`.

Disagreements about trading strategy or performance are not security issues.
Please open a regular issue for those.
