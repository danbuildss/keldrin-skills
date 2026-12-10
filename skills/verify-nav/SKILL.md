---
name: verify-nav
version: 0.1.0
description: Re-checks keldrin's official NAV numbers for a tokenized stock on Base against the chain itself, so nothing is taken on trust. Runs the published keldrin CLI, which reads the Chainlink feed's getRoundData for a sample of served NAV rounds and compares every field. Reports match or MISMATCH per round, with the feed address and the RPC used. Use when the user wants to verify keldrin's NAV data, audit a NAV history before relying on it, or prove the numbers are real. Also for "verify NAV", "is keldrin's NAV correct", "re-check the Chainlink rounds", "don't trust, verify".
---

# Verify NAV

A tokenized stock symbol goes in (for example NVDAc). Out comes `verify-nav.md`: how many served NAV rounds were re-read on chain, how many match, the feed address, the RPC that answered, and every mismatch with its round id.

keldrin serves each stock's official NAV with the Chainlink round id behind every point. This skill lets anyone re-read those rounds from Base with the published `keldrin` CLI, independently of keldrin's own servers for the chain read.

## Prerequisites

- Node.js 20 or newer (for `npx`).
- No account, no key, no wallet. The CLI reads keldrin's free API and a public Base RPC.
- Pin the version for reproducible results: `npx -y keldrin@0.7.3`.

## Ask first

1. **Which stock.** Required. Use the exact token symbol (`NVDAc`, not `NVDA`) or the contract address. See Pitfalls.
2. **How many rounds.** Optional, default 20 (1 to 200). More rounds take longer and make more RPC calls.
3. **Which RPC.** Optional. Default is Base's public RPC (`https://mainnet.base.org`). A user can pass their own with `--rpc=<url>`; never print a URL that holds an API key.

## Budget

Prices as of 2026-12-10. **$0.** The keldrin API calls are free, and the default public RPC is free (it may rate-limit). One run is 1 API call plus one RPC call per round.

## Steps

1. **Find a stock with a NAV feed.** Only stocks with a verified Chainlink NAV feed can be checked (13 on 2026-12-10). `npx -y keldrin@0.7.3 assets <query>` or `GET https://usekeldrin.co/v1/assets` (look for `coverage_level: full`).
2. **Run it.** `npx -y keldrin@0.7.3 verify-nav <SYMBOL> --n=<rounds>` (add `--json` for a machine-readable summary: `symbol`, `feed`, `checked`, `mismatches`, `rpc`).
3. **Read the exit code.** `0` every sampled round matches; `1` at least one MISMATCH; `2` error (unknown symbol, no NAV feed, API or RPC unreachable).
4. **Report.** The summary line (for example `NVDAc: 5/5 served NAV rounds match getRoundData on 0x0468…8513 via mainnet.base.org`), the date range of the sampled rounds, and every MISMATCH line in full.
5. **Write** `verify-nav.md` (see Deliverable) and reply.

## If a step fails

- **`error: no token with exact symbol NVDA`**: use the exact symbol (`NVDAc`) or the contract. The CLI suggests `keldrin assets <query>`.
- **`error: NO_NAV_FEED`**: this stock has no verified NAV feed, so there is nothing to verify. Say so; offer the `tokenized-stock-check` or `dividend-watch` skill instead.
- **`rpc …` error or timeout**: the public RPC may be rate-limiting. Retry once after a minute, lower `--n`, or use the user's own RPC with `--rpc=`.
- **Exit 1 (MISMATCH)**: report it exactly as printed, with the round id. Do not explain it away and do not retry until it passes. Tell the user how to reproduce it.

## Pitfalls

All observed on 2026-12-10 with keldrin@0.7.3.

- **The CLI wants the exact symbol.** `verify-nav NVDA` returned exit 2 (`no token with exact symbol NVDA`), while the REST API accepts `NVDA`. Use `NVDAc`.
- **The sample is spread over the history, not the latest rounds.** The CLI samples evenly from up to 1,000 rounds since 2026-01-01; on this date the newest NVDAc round it checked was from 2026-11-09. Report the sampled date range; this is a spot check of history, not of the live price.
- **`answer` is the raw onchain integer.** For NVDAc, `22224448982` with the feed's 8 decimals is 222.24448982. Don't read it as dollars without the decimals.
- **The NO_NAV_FEED message says "about 14"** tokenized stocks have a NAV feed; `/v1/stats` reported 13 confirmed feeds on the same day. Use the live number.
- **A match proves the served value equals the chain**, not that the NAV is a fair price or that a trade is safe.
- **Which RPC answered matters.** The summary names it. If you use your own RPC, say which provider; if keldrin's own indexer used the same provider, the check is less independent.

## Deliverable

- `verify-nav.md`, sections in this order:
  1. Stock, feed address, CLI version, RPC, time of the run.
  2. Result: rounds checked, matches, mismatches, exit code.
  3. Sampled rounds: round id, answer, updated time, match or MISMATCH (or the date range if long).
  4. What this proves and what it does not.
  5. How to reproduce: the exact command.
  6. The bill.
- Chat reply: the summary line, any mismatch, and the file path.

## The rest of keldrin's skills

| When the user wants | Skill |
|---|---|
| To check a tokenized stock before acting on it | `tokenized-stock-check` |
| Upcoming dividends, splits and multiplier changes | `dividend-watch` |
| How a stock is used as a pair asset on launch platforms | `stock-pair-adoption` (planned) |

## Report the bill

End `verify-nav.md` and the chat reply with every call:

| Call | What it returned | Billed |
|---|---|---|
| keldrin API /v1/assets/NVDAc/nav/history | served rounds | $0 |
| Base RPC getRoundData × 20 | 20/20 match | $0 |
| **Total** | | **$0** |
