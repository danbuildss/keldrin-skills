# Verify run, 2026-12-10 (09:19 UTC)

Published CLI `keldrin@0.7.3` via `npx`, default RPC (Base public RPC, `mainnet.base.org`), no key. Every line is the real output.

| Command | Exit | Result |
|---|---|---|
| `verify-nav NVDAc --n=5` | 0 | `NVDAc: 5/5 served NAV rounds match getRoundData on 0x04689a41629776563E6822F76f2e57D148d28513 via mainnet.base.org` |
| `verify-nav NVDAc --n=3 --json` | 0 | `{"symbol":"NVDAc","feed":"0x04689a41629776563E6822F76f2e57D148d28513","checked":3,"mismatches":0,"rpc":"mainnet.base.org"}` |
| `verify-nav AAPLc --n=5` | 0 | `AAPLc: 5/5 served NAV rounds match getRoundData on 0x787f13dEa48Db0897CbCDD985de77809D837F988 via mainnet.base.org` |
| `verify-nav NVDA --n=5` | 2 | `error: no token with exact symbol NVDA (try: keldrin assets NVDA)` |
| `verify-nav AALc` | 2 | `error: NO_NAV_FEED: no Chainlink NAV feed is indexed for 0xB2000000000000000000004FeB8D277Dd14b08Bb → about 14 tokenized stocks have a NAV feed; corporate actions cover all tokens` |
| `verify-nav ZZZQX` | 2 | `error: no token with exact symbol ZZZQX (try: keldrin assets ZZZQ)` |

Earlier the same morning (07:10 UTC), `verify-nav NVDAc` with the default 20 rounds returned `20/20 served NAV rounds match`; the sampled rounds ran from 2026-08-07 to 2026-11-09.

A mismatch is caught: keldrin's public demo (`node scripts/demo-wrong-data.ts` in danbuildss/Keldrin) points the same CLI at a copy of the API serving one round 1% too high, and it prints `MISMATCH round 36893488147419103263 …` and exits 1 (run 2026-12-10 07:11 UTC).

Total: $0.
