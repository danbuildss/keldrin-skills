---
name: tokenized-stock-check
version: 0.1.0
description: Before an agent or app acts on a tokenized stock on Base, runs keldrin's Asset Check by ticker or contract and reports, in plain words, every check that is not a pass, with its evidence, and what is unknown. Never a "safe to trade" verdict. Use when the user wants to check a tokenized stock before buying, selling, pricing, listing or pairing it. Also for "is NVDAc real", "check this tokenized stock", "is this the right contract for AAPL", "can I trust this token", "pre-trade check", "asset check".
---

# Tokenized stock check

A ticker (NVDA, nvdac, NVDAc) or a contract address goes in. Out comes a short report (`check.md`): which token it really is, the overall status, every check that is not a pass with its reason and evidence, and what keldrin could not establish.

keldrin is the verified record for tokenized stocks on Base. Asset Check runs ten documented checks in one call: identity, issuance, official NAV feed, NAV freshness, market session, verified DEX price, NAV/DEX gap, liquidity, corporate actions and multiplier. Facts with provenance, not advice.

## Prerequisites

None. The Asset Check API is free, needs no account and no key.

- REST: `GET https://usekeldrin.co/v1/assets/{ticker-or-contract}/check`
- Or MCP: add `https://usekeldrin.co/mcp` (for Claude Code: `claude mcp add --transport http keldrin https://usekeldrin.co/mcp`) and call the `check_asset` tool with `{"token": "<ticker or contract>"}`.
- Optional: send the header `x-keldrin-client: <your-app>` so keldrin can warn you before a breaking change. Never send keys, wallets or personal data.

## Ask first

1. **Which token.** Required. A ticker or a contract address on Base (chain 8453). If the user gives a contract from somewhere else (a launchpad, a DM, a chart site), check that exact contract; do not swap it for the one you expected.
2. **What they plan to do.** Optional: buy, sell, price, list, pair or just look. It decides which non-pass checks matter most in the report. It never turns the report into advice.

## Budget

Prices as of 2026-12-10. Asset Check, corporate actions and market context are **free**: a default run is 1 to 3 calls and costs $0. Do not call `/v1/snapshot` or `/v1/report` in this skill: they give 3 free answers a day per network address, then cost $0.05 USDC via x402. Never pay, or ask for a wallet, without the user asking for it.

## Steps

1. **Run the check.** `GET /v1/assets/<token>/check` (or MCP `check_asset`). Read the response headers `x-keldrin-resolved-symbol` and `x-keldrin-resolved-contract` when a ticker was given.
2. **Say which token it is.** Report the resolved symbol and contract. If the user typed `NVDA` and keldrin resolved `NVDAc`, say so in one line. A ticker resolves only when exactly one identity-verified token has it; otherwise keldrin refuses (see If a step fails).
3. **Read the status, then the rule.** `data.status` is one of `verification_failed`, `insufficient_information`, `review_required`, `all_checks_passed`. Quote `data.status_rule` once, so the user sees how it is decided. Report `data.counts` as numbers.
4. **List every check that is not `pass`.** For each: `id`, `result`, `code`, `detail`, `observed_at`, and the key evidence (Chainlink round id, pool and block, SEC filing URL or transaction). Order: `fail`, then `unknown`, then `review`, then `info`. `unknown` means keldrin could not establish it; say "unknown", never guess a value.
5. **Explain coverage.** `data.coverage_level` is `full`, `market` or `identity`. For `market` or `identity`, list `data.missing` in plain words (for example "no official NAV feed is published or verified for this token"). This is normal for most tokens, not an error.
6. **Go one level deeper only where it helps.** If `corporate_action` is not `pass`, or the user plans to hold through a date: `GET /v1/assets/<token>/corporate-actions`. If `nav_freshness` or `nav_dex_gap` needs review: `GET /v1/assets/<token>/market-context`. Both free.
7. **Write** `check.md` (see Deliverable) and reply.

## If a step fails

- **400 `BAD_ADDRESS`** ("is not a contract address, and no tracked token has that ticker"): no single identity-verified token has that ticker, or the address is malformed. Say so. Do not try spellings until something resolves, and do not fall back to a contract found elsewhere. Ask the user for the contract address; `GET /v1/assets` lists every tracked token.
- **429 `RATE_LIMITED`**: wait for `retry-after`, then retry once.
- **5xx or timeout**: retry once after a minute. If it fails again, report that the check could not run. Never fill the report from memory or another source.

## Pitfalls

All observed on 2026-12-10 against the live API.

- **Outside US regular hours, even a fully covered stock shows `review_required`.** NVDAc came back 7 pass, 1 review (`market_session: market_closed`), 0 fail, 0 unknown. Say that the review is the market session, not a problem with the token.
- **Most tokens are `insufficient_information`, by design.** Of 488 tracked tokens, 405 are `identity` coverage and 70 `market`; only 13 have `full` coverage. AALc (identity) and AAOIc (market) each returned 5 unknown checks. Report the unknowns; do not call the token bad.
- **Registered is not issued.** AAPc is in Coinbase's list but has no supply: `issuance: fail (registered_not_issued)`, status `verification_failed`. Nothing can be held or traded.
- **Lookalike tickers are refused, not corrected.** `NVDAX` returned 400; it is not NVDAc. Never "fix" a ticker for the user.
- **`all_checks_passed` is not "safe to trade".** It means every documented check is pass or info at `checked_at`. Say exactly that.
- **Times matter.** Each check has `observed_at`; the whole result has `checked_at`. Report both when a value is more than a day old.

## Deliverable

- `check.md`, sections in this order:
  1. Token: what the user gave, the resolved symbol and contract, `checked_at`.
  2. Status and counts, plus the status rule in one line.
  3. Checks that are not a pass, with reason codes and evidence links.
  4. Coverage and what is missing.
  5. Deeper reads (corporate actions, market context) if step 6 ran.
  6. What this check cannot tell you: it is not a price, not a recommendation, and not a guarantee about the future.
  7. The bill.
- Chat reply: the resolved token, the status, the non-pass checks in one line each, and the file path.

## The rest of keldrin's skills

| When the user wants | Skill |
|---|---|
| Upcoming dividends, splits and multiplier changes | `dividend-watch` |
| To re-check keldrin's NAV numbers on chain themselves | `verify-nav` (planned) |
| How a stock is used as a pair asset on launch platforms | `stock-pair-adoption` (planned) |

## Report the bill

End `check.md` and the chat reply with every call, including failed ones:

| Endpoint | What it returned | Billed |
|---|---|---|
| GET /v1/assets/NVDA/check | 200, NVDAc, review_required | $0 |
| ... one row per call ... | | |
| **Total** | n calls | **$0** |
