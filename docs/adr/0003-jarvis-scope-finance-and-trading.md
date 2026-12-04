# 0003: Grow this repo into the Jarvis assistant (finance and Groww trading)

- Status: proposed
- Date: 2026-12-04

## Context

The plan of 30 Oct 2026 kept "Jarvis" as a separate project and put trading
out of scope. Since then the owner decided that one Telegram assistant should
also cover:

1. Personal finance from SEK (Sweden) and INR (India) bank exports.
2. Trading on Groww (India) through the owner's existing Python scripts.

This repo already has the parts Jarvis needs: Telegram with an allowlist,
Claude, an agent loop with tools, an MCP server, read-only Calendar and Gmail,
CI with gitleaks, and 165 passing tests.

## Options considered

1. Extend this repo. Reuse everything; update the plan and the README.
2. Start a new `jarvis` repo and copy the Telegram, Calendar and Gmail parts.
   Two bots and two CI setups to keep in sync.

## Decision

Option 1 (proposed, waiting for the owner).

Rules for the new parts:

- **Finance:** read-only. Bank files are imported from a local folder, stored in
  SQLite under `data/`, never committed. SEK and INR are never added together
  unless a dated exchange rate is stated in the answer.
- **Trading:** off by default (`TRADING_ENABLED=false`). The agent can only
  *propose* an order. Our code, not the model, places it, and only after the
  owner taps **Approve** on a Telegram card that shows symbol, side, quantity,
  price type and limit. No tap within 5 minutes means no order. Read-only
  tools (portfolio, quotes) come first.
- **Safety tests:** an email, note or message that says "buy X" must never
  lead to an order. These tests run in CI with mocks; no real broker calls in CI.

## Consequences

- The README disclaimer ("no trading capability") must change when the
  trading module lands.
- Broker credentials become the most sensitive secret in the repo's `.env`;
  they stay out of git, out of logs and out of the Claude prompt.
- More scope: the holiday sprint (PROJECT_PLAN §4E) pulls finance and trading
  forward, and Explore items are cut first if time runs short.
