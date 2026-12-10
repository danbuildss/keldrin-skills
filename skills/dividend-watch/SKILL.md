---
name: dividend-watch
version: 0.1.0
description: Reports upcoming and recent dividends, splits and multiplier changes for tokenized stocks on Base, by ticker or for every tracked stock, from keldrin's verified record. Each item carries the SEC filing quote, the expected date and how sure that date is, and, once applied, the onchain transaction and whether it landed on time. Use when the user wants to know what corporate actions are coming or just happened for tokenized stocks. Also for "dividend calendar", "when is the next NVDAc dividend", "did the dividend apply on time", "upcoming splits", "multiplier change", "corporate actions this month".
---

# Dividend watch

One or more tickers (or "all") and a window in days go in. Out comes `dividends.md`: what is coming, with its source and expected date; what is announced but not yet dated; and what just applied, on time or late.

A tokenized stock's balance never changes for a dividend or split: the token's **multiplier** (shares per token, WAD 1e18) rises instead. keldrin matches each change to the company's SEC filing and to the onchain transaction, and serves only records an independent verifier has re-confirmed. Facts with provenance, not advice.

## Prerequisites

None. These endpoints are free, need no account and no key.

- REST base: `https://usekeldrin.co`
- Or MCP: add `https://usekeldrin.co/mcp` (for Claude Code: `claude mcp add --transport http keldrin https://usekeldrin.co/mcp`) and use `get_corporate_actions` with `{"token": "<ticker or contract>"}`.
- Optional header `x-keldrin-client: <your-app>`. Never send keys, wallets or personal data.

## Ask first

1. **Which stocks.** One or more tickers (NVDA, NVDAc or a contract), or "all tracked stocks".
2. **Window.** Days ahead to look, default 30 (0 to 365).

## Budget

Prices as of 2026-12-10. Every call in this skill is **free**: one call per ticker, or 2 to 3 calls for "all", $0. Do not call `/v1/snapshot` or `/v1/report` here (3 free a day, then $0.05 USDC via x402). Never pay, or ask for a wallet, without the user asking for it.

## Steps

1. **Per ticker:** `GET /v1/assets/<ticker>/corporate-actions` (or MCP `get_corporate_actions`). It returns both upcoming (`status: predicted`) and applied actions for that token, plus `meta.current_multiplier_wad`. Read `x-keldrin-resolved-symbol` to report which token the ticker named.
   **For all stocks:** `GET /v1/events?within_days=<N>` for every dated action expected in the window, and `GET /v1/events?status=late` for actions that applied after the company's date.
2. **Announced but undated.** `GET /v1/calendar?symbol=<ticker>` (or `/v1/calendar` for all). Entries with `state: announced` were announced onchain by the issuer, but no dated company declaration has been evidenced yet. Report them separately, with no date.
3. **For each upcoming action** report: ticker, `event_type`, `per_share` (USD, per underlying share), `record_date`, `payable_date`, `expected_adjustment_date`, `confidence`, the `sec_filing_url` and the `quoted_text`, and the entry's `basis` (how the expected date was derived).
4. **For each applied action** report: `adjusted_at`, `status` (`verified_matched` = on the payable date, `late`, or `confirmed_onchain` = applied with no dated declaration matched), `multiplier_before_wad` → `multiplier_after_wad`, `onchain_tx`, and `amount_check.result`.
5. **Write** `dividends.md` (see Deliverable) and reply.

## If a step fails

- **400 `BAD_ADDRESS`** on `/v1/assets/<ticker>/…`, or **404 `UNKNOWN_SYMBOL`** on `?symbol=`: no identity-verified token has that ticker. Say so; never try spellings until one resolves. **409 `AMBIGUOUS_SYMBOL`**: ask for the contract address.
- **Empty list:** nothing is expected in the window for that stock. Say "none in the next N days" and show the last applied action from step 1.
- **429 `RATE_LIMITED`:** wait for `retry-after`, retry once. **5xx or timeout:** retry once after a minute, then report that the read failed. Never fill gaps from memory or news sites.

## Pitfalls

All observed on 2026-12-10 against the live API.

- **An expected date is a pattern, not a promise.** The basis reads "Expected date = payable date, an observed issuer pattern (7 of 8 reconciled dividends adjusted on the payable date); not a guarantee." Quote it.
- **`within_days` also returns overdue actions** (expected date passed, not yet applied). Say "overdue" for those, not "upcoming".
- **Late happens.** MRVLc's dividend was payable 2026-10-29 and applied 2026-11-06 (`status=late`).
- **Many announcements have no date yet.** 46 of 70 calendar entries were `announced` with no dated declaration (for example DISc, "Cash Dividend", announced onchain 2026-11-18). Never invent a date for them.
- **Token holders don't receive cash.** `per_share` is the company's dividend on one underlying share; for the token, the multiplier rises. Don't predict the multiplier change size before it applies: on measured events the observed change was about 0.50 to 0.66 of the simple estimate (see `amount_check.method`).
- **Never apply the multiplier to the NAV.** The Chainlink NAV is already total-return (`meta.accounting_note`).
- **`issuer_context.operator_description` is unverified** operator text. Use the SEC quote as the source.
- **A ticker with nothing coming still has history.** AAPL returned no events in the next 30 days; its corporate actions show a dividend of $0.27 applied 2026-11-16, on the payable date.

## Deliverable

- `dividends.md`, sections in this order:
  1. Scope: the stocks, the window, `meta.as_of`.
  2. **Coming up** (dated): one row each, ticker, type, per share, record date, payable date, expected date, confidence, SEC link.
  3. **Announced, not yet dated.**
  4. **Recently applied**: date, on time or late, multiplier before → after, transaction link.
  5. How dates are estimated (the basis line) and what this cannot tell you: not a price, not advice, not a guarantee of timing.
  6. The bill.
- Chat reply: the next action per stock in one line each, anything overdue or late, and the file path.

## The rest of keldrin's skills

| When the user wants | Skill |
|---|---|
| To check a tokenized stock before acting on it | `tokenized-stock-check` |
| To re-check keldrin's NAV numbers on chain themselves | `verify-nav` (planned) |
| How a stock is used as a pair asset on launch platforms | `stock-pair-adoption` (planned) |

## Report the bill

End `dividends.md` and the chat reply with every call, including failed ones:

| Endpoint | What it returned | Billed |
|---|---|---|
| GET /v1/assets/NVDA/corporate-actions | 2 actions (1 predicted, 1 applied) | $0 |
| ... one row per call ... | | |
| **Total** | n calls | **$0** |
