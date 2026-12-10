# Verify run, 2026-12-10 (09:09 UTC, US market closed)

Live calls to https://usekeldrin.co, no key. Every row is the real response.

| Input | Call | HTTP | Resolved | Status | Counts (pass/review/fail/unknown/info) | Non-pass checks |
|---|---|---|---|---|---|---|
| NVDA | /v1/assets/NVDA/check | 200 | NVDAc, 0xb200…108C | review_required | 7/1/0/0/2 | market_session review (market_closed); liquidity info; multiplier info |
| AAOIc | /v1/assets/AAOIc/check | 200 | AAOIc (coverage: market) | insufficient_information | 3/1/0/5/1 | nav_feed, nav_freshness, dex_price, nav_dex_gap, liquidity unknown; market_session review |
| AALc | /v1/assets/AALc/check | 200 | AALc (coverage: identity) | insufficient_information | 3/1/0/5/1 | same unknowns; dex_price reason no_verified_pools |
| AAPc | /v1/assets/AAPc/check | 200 | AAPc | verification_failed | 2/1/1/5/1 | issuance fail (registered_not_issued) |
| ZZZQX | /v1/assets/ZZZQX/check | 400 | none | BAD_ADDRESS | | "\"ZZZQX\" is not a contract address, and no tracked token has that ticker" |
| NVDAX | /v1/assets/NVDAX/check | 400 | none | BAD_ADDRESS | | same message for "NVDAX" |
| | **Total** | 6 calls | | | | **$0** |

Coverage across all tracked tokens at the same time (GET /v1/assets): 488 tokens; full 13, market 70, identity 405.
