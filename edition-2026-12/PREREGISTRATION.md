# Pre-registration — edition 2026-12

Published with a date before any collection of the edition (PROTOCOL §5). The SHA-256 hash of the archive containing this form, `PROTOCOL.en.md`, `PROTOCOL.fr.md`, `DEFINITIONS.md` and `SERVICES.md` is published alongside it. Any change after the freeze date is a deviation (PROTOCOL §5.3).

## 1. Edition

| Field | Value |
|---|---|
| Organiser (legal name) | Mathieu Morio, publisher of ChessPivot (SIREN 497 719 377, Paris, France) |
| Service of the organiser among the measured services | ChessPivot (`chesspivot`) |
| Where and when this form and its hash are published | https://github.com/mathieumorio/chess-explanations-benchmark · 2026-12-17 |
| Edition id | `2026-12` |
| Protocol version and SHA-256 of `PROTOCOL.en.md` | 1.0.0 · `ff5662da2d28162c2ac45b536c770d8574f2b485888fcefe7ae83cd2b1761967` |
| SHA-256 of `PROTOCOL.fr.md` | `54a426ff6cc8abceba1eb547408bd605975204a195840662b2696ce3c9edb8c0` |
| `DEFINITIONS.md` version and SHA-256 | identified by its hash · `b20140ccd4445fa0637ac1d22d33dd8124f2fa5bbae35ae3160d0e1e33980136` |
| `SERVICES.md` SHA-256 | `3856a7b69fb66391d882d32f1b498ee77c4abeacc26a07a50cbf05b9fa72e026` |
| First publication date (UTC) | 2026-12-17 |
| Freeze date (before the beacon round; no change after this date) | 2026-12-17 |
| Version of this form (1 = first publication) | 1 |

## 2. Randomness beacon (PROTOCOL §4.2)

| Field | Value |
|---|---|
| Beacon | drand (League of Entropy) |
| Chain name and chain hash | `quicknet` · `52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971` |
| Chain public key (pinned in the tool) | `83cf0f2896adee7eb8b5f01fcad3912212c437e0073e911fb90022d3e760183c8c4b450b6a0a6c3ac6a5776a2d1064510d1fec758c921cc22b0e17e63aaf4bcb5ed66304de9cf809bd274ca73bab4af5a6e9c76a4bc09e76eae8991ef5ece45a` |
| Chain `genesis_time` and `period` | `1692803367` · `3` |
| Announced time (UTC) | `2026-12-17T17:30:00Z` |
| Round number (first round emitted at or after the announced time), written here before that time | `34908412` |
| Emission time of that round (UTC) | `2026-12-17T17:30:00Z` |
| How the BLS signature will be verified | built into the tool (py_ecc, pinned key), re-checked offline by `python -m bench.core.beacon verify --round 34908412` |
| Config keys that carry these values | `beacon.announced_utc`, `beacon_round` |

## 3. Corpus (PROTOCOL §4)

| Field | Value |
|---|---|
| Lichess database month | `2013-02` |
| File name and published checksum (SHA-256, database.lichess.org) | `lichess_db_standard_rated_2013-02.pgn.zst` · `c136acdf343293c45252906fee91e3b561fb26a936979f52dbe04bb649a2fd86` |
| Eligibility rule | as PROTOCOL §4.3, deviations: none |
| Selection rule | sha256(seed_bytes ‖ game_id), *n* smallest per stratum over the whole month |
| Reviewed-side rule | sha256(seed_bytes ‖ game_id ‖ "side"), first byte even = White |

| Stratum | Games (*n*) |
|---|---|
| 800-1199/blitz | 4 |
| 800-1199/rapid | 4 |
| 1200-1599/blitz | 4 |
| 1200-1599/rapid | 4 |
| 1600-1999/blitz | 4 |
| 1600-1999/rapid | 4 |
| 2000-2399/blitz | 4 |
| 2000-2399/rapid | 4 |
| **Total** | 32 |

## 4. Services (PROTOCOL §3, `SERVICES.md`)

| Service | Class | Route (1/2/3/4) | Mode (auto/assisted) | Free offer used (no account / free account) or plan decided and price | UI language | Terms read on (date, URL) |
|---|---|---|---|---|---|---|
| ChessPivot | measurable; service of the organiser | 1 | auto | no account | en | the organiser's own service |
| Chessigma | measurable | 1 | auto | no account (guest session) | en | 2026-11-20, chessigma.com/tos |
| Chess.com | measurable | 1 | assisted | free account; the free offer gives the written review of one game a day | en | 2026-11-20, chess.com/legal/user-agreement |
| DecodeChess | measurable | 1 | auto | plan decided: "Unlimited", 8.25 USD a month, already held by the operator at the freeze date | en | 2026-11-20, decodechess.com/terms-of-service |
| Lumichess | measurable | 1 | auto | no account (the per-move comment) | en | 2026-11-20, lumichess.com/terms |
| ScanChess | measurable | 1 | auto | free account; one "AI coach explanation" per game, taken only from the free allowance published by the service on 2026-12-17: two a week on the Free plan, five a day during the 7-day Pro trial that the service starts without a card on a new account's first review (once per person). The account is in that trial until about 2026-12-24 and on the Free plan afterwards; the days of each are published. No credit is spent | en | 2026-11-20, scanchess.com/terms; 2026-12-17, scanchess.com/pricing |
| Sensei Chess | measurable | 4 | auto | free account; the free offer explains the key positions of one game a day | en | 2026-11-20, senseichess.com/terms |

Every service is measured on its free offer (PROTOCOL §6.7), except DecodeChess, measured on the plan named above and published with the mention of that plan. No other plan is bought.

Usage limits and the collection window. Chess.com and Sensei Chess give one game a day: 32 games take 32 days. ScanChess gives five explanations a day during the trial, then two a week. A game that these limits leave uncollected when the window closes is recorded and published like a failure (PROTOCOL §6.7, §6.8).

Texts not reproduced (PROTOCOL §14.6): DecodeChess, whose terms (§14) give "no right… to copy, reproduce… any of the DecodeChess Content". Its figures, claims, verdicts and certificates are published; its texts, the quotations taken from them and its captures are not.

Services not measured in this edition, each with its reason; every other service is classified in `SERVICES.md`:

| Service | Class | Reason |
|---|---|---|
| Chessdock | not measured in this edition | access blocked by the site's protection against automated access; the collection stops on such a challenge (PROTOCOL §6.6) and no operator session was planned for it |
| Chessflare | not measurable on the drawn corpus | its synchronisation reads only the rated games of a linked Lichess account; a replayed game is casual |
| Take Take Take | not measurable on the drawn corpus | reads only the games of a linked account and refuses a Lichess BOT account |
| Chessvia | not measured in this edition | written per-move explanations reserved for a paid plan; no plan decided |
| ChessMind AI | excluded from collection | its terms forbid automated access and use for benchmarking without permission; no permission held |

## 5. Engine and verifier (PROTOCOL §8)

| Field | Value |
|---|---|
| Engine name and exact version (binary SHA-256; config key `engine_sha256`; OS of the binary) | Stockfish 18 · `c86215fa1977d53b82ed854540a4c7b025be4cd042276c85ba3de53fb9118911` · Windows x86-64 |
| Reference depth | 20 plies |
| Node cap per search | 30,000,000 |
| Check depth (borderline detection) | 26 plies |
| Threads / hash size (MB) | 1 / 16 |
| Hash state | cleared (`ucinewgame`) before every search |
| Root moves compared in one search | given in sorted UCI order |
| python-chess version | 1.11.2 |
| Calibration: puzzle database file and checksum (SHA-256 of the local file, downloaded from database.lichess.org) | `lichess_db_puzzle.csv.zst` · `7b0d235fa40cfd7fdb7df1fec56a96b3b6ee1496b32ed2eb05be90d0ebf94253` |
| Calibration: puzzles per theme, agreement threshold, false-alarm threshold (PROTOCOL §10.4) | 100 · 80 % · 20 % |
| Calibration result file (`cache/calibration.json`) | produced on the day of the beacon round, by the frozen version of the code, with the beacon value as sampling seed (PROTOCOL §10.2); its SHA-256 is written to the journal and published in the reproducibility report |

## 6. Extraction (PROTOCOL §7)

| Field | Value |
|---|---|
| Extractor 1: vendor, exact model id | Anthropic · `claude-opus-5-5` |
| Extractor 2: vendor, exact model id (different vendor) | Google · `gemini-3.6-flash` |
| Temperature | 0 |
| Version identifier of the extraction instructions (PROTOCOL §7.8) | `extract-v1.7-2026-12-07` |
| SHA-256 of the extraction instructions (system prompt) | `ac42347051e9f354ee1ce29470dba1db326313cce5331c8218d81a3dcfb53c91` |
| Extraction validation made with these instructions and these two models (PROTOCOL §7.7) | made on 2026-12-17 on a development corpus: injected errors, 240 of 240 end in a "false" verdict and 0 "false" on the 60 unmodified texts (result file SHA-256 `a70879de4473e4bbe9458f7149d69f1f2642b580acc4438f087e775a3ea14214`); hand-annotated sample of 30 texts, recall 112/117, precision 112/112 (result file SHA-256 `85631f02181f95f86243e5b38079944088adc314cb096c5fa9741f4928b72107`) |

## 7. Code

| Field | Value |
|---|---|
| Repository commit of the version that will run | `55dc3d0f7e472085dc5e4e0a4d6c1175c12f289e` |
| SHA-256 of the archive of that version (PROTOCOL §9.1) | `1fe2bd086c1bb2ab98a991195090e158ca030b784538d3473ea8f16ea010414f` |
| Date of the freeze of the code | 2026-12-17 |
| SHA-256 of `requirements.lock` | `c191eb490d7b81fcfee43f7dfac42b9d23c19032b5011b5f39a7972f17764f09` |
| Python version | 3.13.3 |
| SHA-256 of the edition config file (`configs/edition-2026-12.json`) | `750ccdc7a6fb1930974f8a8acb000d313d35f24e9c0d95d1246b3e14a407caa9` |
| Execution | by the organiser: `python -m bench run-all --config configs/edition-2026-12.json --run-dir runs/edition-2026-12`; each service is collected once (PROTOCOL §6.5) |

## 8. Calendar (PROTOCOL §5.2)

| Step | Dates (UTC) |
|---|---|
| Collection window (one collection per service, spread over as many days as the usage limits of the free offers require) | 2026-12-17 – 2027-01-21 |
| Planned publication | 2027-01-26 |
| Each vendor receives its record (PROTOCOL §13.1) | the day of publication |
| Examination of every contest, of complaints about rules and of reports of collection defects | as they arrive, from publication on, with no time limit |
| Corrections (PROTOCOL §13.3) | each one published with its date in the correction log; corrected data files published alongside the original ones |

## 9. Statistics (PROTOCOL §12)

| Field | Value |
|---|---|
| Bootstrap resamples | `bootstrap_resamples` = 2000, over games, without strata |
| Interval | 95 %, percentile |
| Bootstrap seed | `bootstrap_seed` = 20261119; one generator per figure, seeded as in PROTOCOL §12.3 |
| Borderline verdicts (PROTOCOL §9.3) | keep the verifier's verdict; counted per service, split into chess-reading and engine-precision reasons |
| Contested verdicts (PROTOCOL §9.4, §9.5) | every contest examined; a verdict changed only if the contest shows the certificate to be wrong; every contest published in full with its outcome; per service, contests received, verdicts changed, verdicts upheld, all zero at publication |

## 10. Roles, contacts and costs

| Role | Name | Contact | Confidentiality declaration signed on |
|---|---|---|---|
| Organiser, and sole operator | Mathieu Morio | contact@chesspivot.com | — |

The organiser holds every account himself, the two Lichess BOT accounts of route 4 included.

| Field | Value |
|---|---|
| Direct costs planned (PROTOCOL §2.1) | extraction API usage, estimated at 40 to 100 USD and capped at 150 USD by the config; the DecodeChess plan, 8.25 USD a month for the months of the collection |
| Address for contests, complaints about rules and reports of collection defects | contact@chesspivot.com |
| Page that carries the results and the correction log | https://www.chesspivot.com/en/chess-explanation-benchmark (English) · https://www.chesspivot.com/fr/comparatif-explications-echecs (French) |
| Address for vendors' comments on this pre-registration | contact@chesspivot.com |

## 11. Amendments

| Version | Date | Change | Reason |
|---|---|---|---|
| 1 | 2026-12-17 | first publication | — |

Organiser: Mathieu Morio. Date: 2026-12-17.
