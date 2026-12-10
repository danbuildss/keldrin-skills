# Verify run, 2026-12-10 (09:13 to 09:15 UTC)

Live calls to https://usekeldrin.co, no key. Every row is the real response.

| Call | HTTP | Returned |
|---|---|---|
| /v1/events?within_days=30 | 200 | 14 dividends, all `predicted`, window 2026-12-10 to 2027-01-09 (e.g. GOOGLc $0.22 expected 2026-12-14; NVDAc $0.25 expected 2026-12-23; HPQc $0.31 expected 2027-01-06) |
| /v1/assets/NVDA/corporate-actions | 200 | resolved NVDAc; 2 actions: predicted $0.25, payable 2026-12-23; verified_matched $0.25 applied 2026-10-01 on the payable date, multiplier ×1.000537939576369481, amount_check fits |
| /v1/events?symbol=NVDA&within_days=30 | 200 | 1: NVDAc predicted 2026-12-23, $0.25 |
| /v1/events?symbol=AAPL&within_days=30 | 200 | none |
| /v1/assets/AAPL/corporate-actions | 200 | resolved AAPLc; dividend $0.27, payable 2026-11-16, applied 2026-11-16 (verified_matched), amount_check fits |
| /v1/events?status=late | 200 | 1: MRVLc $0.06, payable 2026-10-29, applied 2026-11-06 |
| /v1/calendar | 200 | 70 entries: 46 announced (no dated declaration), 17 upcoming, 7 applied |
| /v1/calendar?symbol=DIS | 200 | 1: DISc `announced`, "Cash Dividend", announced onchain 2026-11-18, no date |
| /v1/calendar?symbol=NVDA | 200 | 2: applied 2026-10-01 $0.25; upcoming 2026-12-23 $0.25 |
| /v1/events?symbol=ZZZQX | 404 | UNKNOWN_SYMBOL, "no identity-verified token has that ticker" |
| **Total** | 10 calls | **$0** |
