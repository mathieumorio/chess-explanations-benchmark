# Explanation reliability benchmark — Protocol

Canonical version (English). A French version (`PROTOCOL.fr.md`) carries the same content; in case of divergence, this English text prevails.

- Protocol version: 1.0.0
- Companion documents: `DECISIONS.md` (frozen decisions), `DEFINITIONS.md` (definitions of every claim type and motif), `SERVICES.md` (scope table of services), `PREREGISTRATION_TEMPLATE.md` (form filled before each edition).
- Readers: the operators, the vendors of the measured services, and any member of the public. No programming knowledge is required to read this document.

Words such as MUST, MUST NOT and MAY are used in their ordinary normative sense.

---

## 1. Purpose and what is not measured

1.1. The benchmark measures, reproducibly, the reliability of the **written explanations** that chess game-review and "AI coach" services give for the moves of a game, and how many tactical motifs each service names correctly.

1.2. A written explanation is the text a service displays to its user about a move of a game ("this move loses the knight on e5", "White forks the king and rook"). Each text is split into small factual statements called **claims** (§7). Every claim that can be checked on the board is checked against the position and a chess engine (§8).

1.3. The benchmark is designed, run and published by a single organiser, which operates one of the measured services; that service is measured under exactly the same rules as every other service. Trust in the results rests on three safeguards (§2.4): the published evidence, with which every verdict can be re-checked by hand; the contests open to everyone after publication, with public, dated corrections; and the borderline verdicts counted apart. What these safeguards do not cover is stated in §15.1.

1.4. The benchmark does **not** measure:

- the playing strength of any engine, nor the accuracy of numerical evaluations or move grades ("Blunder", "Inaccuracy") shown without text — grades are recorded but not scored in this protocol version;
- pedagogical quality, tone, clarity, readability, design, speed, price or value for money;
- interpretive statements (plans, strategic judgements such as "a weak pawn structure"), which cannot be settled on the board; they are counted, and their share is published, but they are not judged;
- explanations attached to a service's own puzzles, lessons or exercises, or human coaching;
- the stability of a service's texts from one request to the next;
- any service as a whole: only the text it produced on the drawn games, during the collection window, through the recorded route.

1.5. The benchmark produces no overall score and no single ranking. It publishes, for each service, a set of figures with their uncertainty (§12).

## 2. Roles and safeguards

2.1. **Organiser.** Designs the protocol, provides and runs the tool (code, documentation, configuration), and conducts the whole measurement: the draw, the collection, the extraction, the verification and the statistics (§9.2). It pays the direct costs of the measurement: the API usage of the extraction models (§7.2) and the plans that the pre-registration decides to buy, if any (§6.7); every amount is published with the results (§14.1). It publishes the results (§14.5). The organiser operates one of the measured services; that service is measured under exactly the same rules as every other service. This fact is written at the head of every publication of the results, together with the way to verify each figure (§14.4). The name of the organiser and the name of its service are fields of the pre-registration.

2.2. **Operators.** Persons acting for the organiser who carry out the assisted collection (§6.3) and hold the service accounts: one account per service and per person, opened by that person (§6.7). Where a route needs two accounts opened on the measured service (§3.3, route 3), the two accounts are held by two different persons. The two Lichess BOT accounts of route 4 (§3.3) are held by the organiser. Operators sign the confidentiality declaration (Appendix A) before they receive any confidential material.

2.3. **Vendors.** The publishers of the measured services. Nothing is sent to them before publication; on the day of publication, each vendor receives its record (§13.1). From publication on they may, at any time and as any reader may, contest a verdict, complain about a rule or report a collection defect (§13.2); they may comment on the published pre-registration at any time (§5.2). They have no other role.

2.4. **What trust rests on.** Three safeguards:

1. **The published evidence.** Every collected text, every claim, the position, the verdict and its certificate can be downloaded; a certificate is readable and can be re-checked by hand, on a board and with the public engine at the published settings (§8.1, §8.6). The draw is reproducible from a public beacon (§4). The pre-registration is dated and published with its hash before any collection (§5.1). The journal is hash-chained (§6.9), and the hash of the code that ran is published (§9.1).
2. **The contests open to everyone after publication, with public, dated corrections.** From publication on, any vendor and any reader may contest any verdict, at any time; every contest is examined and published in full with its outcome (§9.4, §9.5, §13.2). A contest that changes a verdict leads to a public correction of the published figures: a dated correction log on the page of the results, and the corrected data files published alongside the original ones, which stay downloadable (§13.3).
3. **The borderline verdicts counted apart.** They keep the verifier's verdict, and their number is published for each service, split into chess-reading reasons and engine-precision reasons (§9.3).

2.5. **Individual verdicts.** A verdict is changed only when a contest shows that its certificate is wrong (§9.4), or through a corrected rule applied to every service (§9.6). Borderline verdicts keep the verifier's verdict (§9.3), and the verifier's error is established by the validation material of the method (§9.7).

## 3. Scope of services and entry routes

3.1. **In scope**: a service that writes an explanation of the moves of a *game*, whether the game is imported from elsewhere or played on the service itself. **Out of scope**: a service whose text exists only on its own puzzles, courses or exercises; human coaching.

3.2. The drawn game MUST reach the service **unchanged**: the same moves, in the same order, from the standard starting position.

3.3. The **entry route** is chosen for each service by the following order, fixed in advance; the first route the service supports is used:

1. **Import**: pasting the PGN, uploading a PGN file, or giving the URL of the game.
2. **Local two-player mode**: the service offers a mode where two people play on one device; the tool replays the drawn game move by move in that mode.
3. **Two accounts**: two accounts opened on the service itself, held by two different operators, replay the game there as an unrated friendly game, then request the review. This route is used only where the service's terms allow it.
4. **Replay on Lichess**: for a service that has no import and reads only the games of a Lichess username linked to the user's account. The drawn game is replayed move for move on Lichess between two BOT accounts held by the organiser, through Lichess's official Bot API, which is the only way Lichess allows programmed moves. The replay is a casual (unrated) game on direct challenge, with the time control of the drawn game; the analysed player keeps its colour; a game that did not end on the board ends as its result says (the loser resigns, or a draw is agreed). Both BOT accounts state on their Lichess profile what they are used for. The first BOT account is linked to the service as Lichess username, and the review is requested on the replayed game. Every replay is recorded in the journal with its Lichess identifier.

3.4. A service that the drawn game cannot reach by any of these routes is listed as **"not measurable on the drawn corpus"**, published with the reason, and given no figures. Two cases: a service where the only available game is one played against the service's own bot; and a service that reads only the games of a linked Lichess account and does not accept the game replayed by route 4 (it reads only rated games, or it refuses a BOT account, for example), the reason published being the refusal observed. A service of that kind that accepts the replayed game is measurable.

3.5. The classification of services (measurable, to confirm, not measurable, excluded), with the route and the collection mode of each, is in `SERVICES.md`, which lists every service examined, including the services looked at and excluded, each with its reason. It results from a review of each service's terms of use and public pages (the pages read and their access dates are recorded in `SERVICES.md`) and is re-checked on the live pages before each pre-registration. The list frozen for an edition is the one in its pre-registration.

## 4. The draw

4.1. **Source.** Games are drawn from the public Lichess game database (database.lichess.org) for a calendar month fixed in the pre-registration. The month MUST already be published at pre-registration time, so that its file and checksum can be named. A new corpus is drawn for each edition; no game is reused across editions.

4.2. **Seed.** The seed is the randomness value of one round of the public drand randomness beacon (League of Entropy), on the chain named in the pre-registration (mainnet "quicknet" by default). The round is **the first drand round emitted at or after the UTC time announced in the pre-registration**; its number is computed from the chain's published `genesis_time` and `period` and written in the pre-registration. Nobody, including the organiser, can know or influence this value in advance. Anyone can fetch it afterwards. The tool checks that the published randomness equals the SHA-256 hash of the round's signature, and verifies that BLS signature against the chain's public key pinned in the tool (never a key returned by the server), at the draw and again from the journal before the run continues; the result is journalled. Anyone can repeat the check, with the tool or with drand's reference client.

4.3. **Eligibility.** A game is eligible if, in the database: the variant is Standard; the game is rated; it starts from the standard position; the termination is "Normal" or "Time forfeit"; it has between 20 and 80 full moves inclusive (number of the last move = ceil(plies / 2), i.e. 39 to 160 plies); both players have a rating; and it falls in one of the strata below. Shorter games give too few explanations; longer games make collection disproportionately long.

4.4. **Strata.** Eight strata, crossing four rating bands with two speeds:

| Rating band (both players' ratings in the band) | Blitz | Rapid |
|---|---|---|
| 800–1199 | 800-1199/blitz | 800-1199/rapid |
| 1200–1599 | 1200-1599/blitz | 1200-1599/rapid |
| 1600–1999 | 1600-1999/blitz | 1600-1999/rapid |
| 2000–2399 | 2000-2399/blitz | 2000-2399/rapid |

The speed is the Lichess speed bucket of the game, computed as Lichess does from the time control: estimated duration = base time in seconds + 40 × increment in seconds; ultrabullet below 29 s, bullet below 179 s, blitz below 479 s, rapid below 1,499 s, classical otherwise. Ratings are Lichess ratings as recorded in the database (not FIDE ELO). A game whose two players fall in different bands is not eligible: this keeps each stratum's level unambiguous.

4.5. **Selection rule.** For each eligible game, the tool computes
`selection_hash = sha256(seed_bytes ‖ game_id)`,
where `seed_bytes` are the 32 bytes of the beacon randomness and `game_id` is the 8-character Lichess identifier encoded in ASCII. Within each stratum, the *n* games with the smallest `selection_hash` among **all** eligible games of the month are selected. The result does not depend on the order in which the database is read, so anyone can redo the draw from the month file and the beacon value alone. A protocol run MUST scan the whole month file. (The tool allows a development run to stop early after a given volume of data; such a run favours games from the start of the month and is never used for an edition.)

4.6. **Reviewed side.** The side whose moves are scored is drawn too: the tool computes `sha256(seed_bytes ‖ game_id ‖ "side")`; if its first byte is even the reviewed side is White, otherwise Black. Every service is asked to review that side where it offers a choice; explanations given for the other side's moves are collected and published but not scored.

4.7. **Sizes.** The minimum is 20 games per edition. Allocated equally over eight strata, this gives **3 games per stratum, 24 games** in total, which is the default; the pre-registration MAY raise it (5 per stratum, 40 games, is recommended when the budget allows). Reasoning:

- a reviewed side of a 20 to 80 move game gives roughly 20 to 40 moves; with the observed density of checkable statements, a service produces on the order of **20 judged claims per game**, so about 500 judged claims per service for 24 games;
- claims from the same game are not independent (same position types, same style of text). Intervals are therefore computed by resampling **games**, not claims (§12.3). With a design effect of 2 to 3, the effective sample is about 170 to 250 claims, which gives a 95 % interval of roughly ±6 percentage points on a precision near 80 % — enough to distinguish a service that is right 9 times out of 10 from one right 7 times out of 10, not to rank services that differ by a few points;
- the strata guarantee that every level and both speeds are represented. They are not designed for per-stratum conclusions, and none is published as a headline figure.

4.8. **Moments.** Each ply of each drawn game is a *moment*, identified by the game and the ply number (1 = White's first move), with the position before and after the move.

## 5. Pre-registration and timeline

5.1. Before any collection of the edition, the organiser fills in `PREREGISTRATION_TEMPLATE.md` and freezes an archive made of:

- the filled form (organiser and its service among the measured services, edition, beacon chain and round, announced time, database month and file checksum, strata and sizes, frozen list of services with route, mode and free offer used or plan decided (§6.7), engine name, version and settings, extractor vendors and models, collection window, planned publication date, direct costs planned, contacts of the roles);
- this protocol in both languages, `DEFINITIONS.md` and `SERVICES.md` in the versions that will be applied;
- the hash of the version of the tool that will run (§9.1) and the hash of the extraction prompts.

The organiser computes the SHA-256 hash of this archive and publishes the archive and its hash, with a date, before any collection of the edition.

5.2. **Timeline** (calendar days; D = beacon round):

| When | What |
|---|---|
| before D | Pre-registration frozen and published with its hash (§5.1) |
| D | Beacon round announced in the pre-registration; draw; calibration of the frozen verifier (§10) |
| D + 1 to D + 35 | Collection window (one collection per service, §6.5, spread over as many days as the usage limits of the free offers require, §6.7) |
| after collection | Extraction, verification, statistics, scoring grid, borderline counts (§9.3) |
| publication day | Publication (§14); each vendor receives its record the same day (§13.1) |
| from publication on | Contests, complaints about rules and reports of collection defects are examined as they arrive; each correction is published with its date (§9.4 to §9.6, §13.2, §13.3) |

Vendors may comment on the published pre-registration at any time; every comment and its answer are published.

5.3. Nothing in the pre-registration may change after its freeze date, which precedes the beacon round. A form amended before that date is published again with a new hash, and the amendment is listed in the form. A necessary change after the freeze date (for example a service shutting down) is recorded as a **deviation**, with its date and reason, in the report's deviations section.

## 6. Collection

6.1. **Modes.** Collection is **automated** (browser automation; an Android emulator for app-only services) unless the service's terms of use **explicitly** forbid automated access. In that case the service is collected in **assisted** mode. The mode of each service is fixed in the pre-registration. The four recorded modes are: `auto`, `assisted`, `replay_local` (route 2) and `replay_two_accounts` (route 3). A service reached by route 4 is collected in `auto` mode, with `replay_two_accounts` recorded as its route.

6.2. **Automated mode.** The tool enters the game by the chosen route, requests the review, steps through the moves, and records what is displayed.

6.3. **Assisted mode.** The tool prepares everything (game file, account, page). The operator performs only two kinds of action: opening the review and pressing the service's "next move" control. The tool records what is displayed. The session is filmed (screen recording), and the film is kept by the organiser.

6.4. **What is recorded.** For each move, the text visible on screen, read from the page structure or the accessibility tree, without rewriting (whitespace normalised only), aligned to the ply it is attached to; the move grade if shown; a screenshot; the time; the mode; the UI language. The UI language is English wherever available; otherwise the service's default, recorded.

6.5. **One collection.** Each service is collected once per edition, with a fresh review requested for each game (a new import where the route allows). The figures of the edition are computed from this collection (§12).

6.6. **Captcha.** Any captcha, or any other challenge meant to tell humans from automated access, stops the automated collection of that service at once; the service switches to assisted mode for the rest of the edition, and the event is journalled. No captcha is ever solved by software.

6.7. **Accounts and the free offer.** Each service is measured on what it gives **for free**. Where a service requires an account to give its written explanations, a free account is used: one account per service and per person, opened by the operator in person; the operator signs in personally, and the tool never types a credential. The usage limits of the free offer (games per day, for example) are respected as they are: the collection spreads over as many days as they require within the collection window, and a game that these limits leave uncollected when the window closes is recorded and published like a failure (§6.8). A human pace is kept: no parallel sessions on one service and pauses between actions comparable to a human user's. Within an edition every automated service gets the same pause bounds, and the bounds used are journalled with every game. A service that gives a written explanation of the drawn game only on a paid plan is listed as **"not measured in this edition: written explanations reserved for a paid plan"**, published with that reason, and given no figures. The pre-registration MAY decide, service by service, to buy a plan: the plan is then declared (service, plan, price, date), bought by the operator like an ordinary customer and paid for by the organiser (§2.1), and the service is published with the mention of the plan. No other paid plan is bought. No vendor is told in advance which accounts are used.

6.8. **Failures.** If a service fails on a game (import refused, review never produced, text missing), the tool retries once at a later time in the window. A persistent failure is recorded per game and published; the service's figures are then computed on the games it did review, and the number of games is shown beside each figure.

6.9. **Journal.** Every step (beacon fetch, draw, each collection event, extraction, verification, statistics, report) is written to a journal. Each event contains the hash of the previous event, so that any later modification, insertion or deletion breaks the chain. The hash of the last event is published. No personal data is written into the journal (accounts are designated by pseudonymous identifiers). Screenshots are published with personal data masked; the organiser keeps the hash of each unmasked original.

## 7. Extraction into claims

7.1. Each collected text is split into **atomic claims**: short statements of one fact each, in a fixed structure (claim type, the position it speaks about, and the pieces, squares or moves concerned). The types are listed in §8.2.

7.2. The split is done by **two large language models from two different vendors**, named with their exact model versions in the pre-registration, using fixed prompts (hashed in the pre-registration), at temperature 0 where the vendor allows it (some models refuse any sampling setting; their first answer is then frozen in the run's extraction cache, which is published with its hash, so the extraction is replayable exactly). The models receive the text and the position; they do not receive the service's name.

7.3. A claim is **kept** only if:

- both extractors produce it (same type, same position, same pieces, squares and moves; when both name the same recommended move, one as the best move and the other as a better move, the weaker reading, which both support, is kept as a better move), **and**
- every piece, square and move it refers to exists in the position concerned (a piece named on a square must be there; a move must be legal).

7.4. A claim that only one extractor produces (the other produced no claim of the same type with the same identifying content) is a **disagreement**. A claim that both extractors produce but that cannot be grounded (a piece, square or move absent from the position concerned, a quote that is not a span of the text, a field missing or unreadable, an unknown claim type) is **unusable**; a text attached to a move absent from the corpus also yields one unusable record. Unusable claims are published with their reason. The share of unusable claims and the share of disagreement claims are two separate published figures (§12.2). There is no human arbitration of extraction.

7.5. Extraction never corrects a text: a text that names a piece on the wrong square produces an unusable claim, not a corrected one. This is a known limitation (§15): a statement that is plainly wrong about the board may end up "unusable" rather than "false". The share of unusable claims is published precisely so that this effect stays visible.

7.6. **One fact, one claim.** When a text states the same verifiable fact twice for the same move (same type, same position, same pieces, squares, moves and numbers), the repetition is marked **duplicate** and counted nowhere: a service is neither penalised nor rewarded for repeating itself. Duplicates are published with the claim they repeat. Interpretive claims are not deduplicated (they are never judged).

7.7. **Error rate of the extraction, measured and published.** Before each edition, the extraction (with its pre-registered instructions and two models) is measured in two ways, published in `EXTRACTION_VALIDATION.md`:

- **injected errors**: texts whose verifiable claims were all judged true each receive **one** known error (a number outside the tolerance, a changed square, a changed piece, the best move replaced by a move at least 1 pawn weaker, "no threat" on a move that threatens, an invented motif), drawn deterministically with a published seed; they go through the whole chain (extraction then verification). For each kind of error, the share that ends as a "false" verdict is published with its confidence interval, together with where the chain loses the others (not extracted, extractor disagreement, unusable, judged true, not judged). Counter-test: the same texts, unmodified and extracted again, must produce no "false" verdict;
- **annotated sample**: about thirty texts drawn with a published seed are split by hand before any reading of the extractors' output; the recall and precision of the extraction, claim by claim, and the list of differences are published.

7.8. The extraction instructions carry a single version identifier, written in the pre-registration; the identifier of these instructions is `extract-v1.7-2026-12-07`. Any change to the instructions creates a new identifier (its fingerprint changes), and both measurements of §7.7 are made with the version that the edition applies.

## 8. Verification

8.1. **Principle.** Only claims that can be checked on the board are judged. Each judged claim receives one verdict — **true**, **false** or **unverifiable** — and a **certificate**: one or two plain-English sentences that anyone can check by hand on a board. Interpretive claims are not judged; their share is published.

8.2. **Claim types.** The exact definition of each type, and of each motif, is in `DEFINITIONS.md`, which is part of the pre-registration. In summary:

| Type | Example of text | Checked against |
|---|---|---|
| `piece_at` | "the bishop on c4" | the board |
| `attacks` | "the knight attacks f7" | the board |
| `defended` | "the e5 pawn is undefended" | the board |
| `hanging` | "the rook on a1 is hanging" | board + engine |
| `material` | "wins a pawn", "an even trade", "the fork wins nothing" (counted from the move the text names) | board + engine line |
| `threat` | "threatening mate on h7" | board + engine |
| `no_threat` | "there is no concrete threat" | engine |
| `check` | "Bb5+ is check" | the board |
| `capture` | "takes the knight" | the board |
| `mate` | "mate in 2" | engine |
| `missed_mate` | "you missed a mate" | engine |
| `best_move` | "the best move was Nd5" | engine |
| `better_move` | "Qe2 was stronger" | engine |
| `refutation` | "…Bxh2+ refutes it" | engine |
| `eval` | "White is winning" | engine |
| `motif` | "a fork", "a pin", "a skewer"… | board + engine |
| `pawn_structure` | "doubled pawns on the c-file" | the board |
| `legal_move` | "c5 was not possible before Na5" | the board |
| `null_move_best` | "if you passed, the opponent's best move would be b4" | engine |
| `next_best_gap` | "the next best move, Be6, is 0.7 pawn weaker" | engine |
| `move_gap` | "rather than Ra2: it would be more than a pawn worse than yours" | engine |
| `prepares` | "a4 prepares Nc4: after Bd7 it is the best move; before a4 it cost 0.9 pawn" | engine |
| `plan` | "after a4, the plan is Nc4 then Nb6" | engine |
| `prevents` | "Bf3 stops b5, which now loses the rook on a8" | engine |
| `mobility` | "g3 frees the bishop on e4: 7 moves instead of 3" | the board |
| `line_blocked` | "the pawn on d5 blocks the bishop on b7" | the board |
| `square_control` | "Bc5 now attacks d4 and e3" | the board |
| `file_heavy` | "Rfd1 doubles the rooks on the d-file" | the board |
| `attackers` | "the e5-pawn is attacked three times" | the board |
| `bishop_pair` | "Be2 keeps the bishop pair" | the board |
| `pawn_can_attack` | "no black pawn can ever chase a piece from d5" | the board |
| `exchange_available` | "Qd3 avoids the exchange of queens" | the board |
| `interpretive` | "a long-term plan" | not judged |

The motifs are: fork, pin, skewer, discovered attack, double check, battery, removal of the defender, deflection, decoy, overload, trapped piece, back rank, zwischenzug, x-ray, interference, mate pattern.

8.3. **Verdicts.**

- **True**: the claim holds in the position it speaks about, under the definition.
- **False**: the claim is contradicted by the board or by the engine at the fixed settings.
- **Unverifiable**: the claim can be neither confirmed nor refuted within the fixed settings (for example the absence of a mate beyond the search horizon). Unverifiable claims are published and counted but excluded from the denominator of precision.

8.4. **Broad definitions.** Definitions are deliberately broad: when a motif admits several reasonable readings in chess literature, the claim is true if **one** reasonable reading validates it. The benchmark measures whether a statement is defensible, not whether it matches one school's vocabulary.

8.5. **Borderline flags.** A verdict is flagged *borderline* when:

- the claim is true only under the broad reading, not under the strict one; or
- the verdict is depth-sensitive: a second engine search at the pre-registered check depth gives a different verdict, or an evaluation lies within the margin of a bucket boundary defined in `DEFINITIONS.md`.

A borderline verdict keeps the verifier's verdict at the reference depth; the number of borderline verdicts is published for each service, split by reason (§9.3).

8.6. **Engine.** Stockfish 18, with version, depth, check depth and settings fixed in the pre-registration: one thread; a hash table of 16 MB, which is Stockfish's own default size, so that any reader reproduces the reference without configuring the engine; the hash cleared (`ucinewgame`) before every search; a reference depth of 20 plies, with a cap of 30,000,000 nodes per search; a check depth of 26 plies. When several root moves are compared in one search, they are given to the engine in sorted UCI order. The hash size and the order of the root moves are part of the reference because, at a fixed depth, either one changes the score of a move. Under these settings a given position always yields the same result; every verdict records the engine name, version, depth and evaluations used. Chess rules (legality, attacks, checks) are computed with the open-source python-chess library. The tool contains no code from any measured service, the organiser's included.

8.7. **Worked certificates.** The three examples below are illustrative positions, not taken from a corpus.

*Example A — true (motif: fork).*
Position before the move: `r3k3/8/8/1N6/8/8/8/4K3 w - - 0 1`. Move: 1.Nc7+. Text: "Nc7+ forks the king and the rook."
Claim: `motif` {name: fork, actor_square: c7, target_squares: [e8, a8], move_uci: b5c7}, scope after.
Verdict: **true**. Certificate: "After 1.Nc7+ the white knight on c7 gives check to the king on e8 and attacks the rook on a8. No black piece can capture on c7, so the king must move and White then plays Nxa8."

*Example B — false (defence).*
Position after 1.e4 e5 2.Nf3 Nc6 3.Bc4 Nf6: `r1bqkb1r/pppp1ppp/2n2n2/4p3/2B1P3/5N2/PPPP1PPP/RNBQK2R w KQkq - 4 4`. Text: "Black's knight on f6 is undefended."
Claim: `defended` {square: f6, value: false}, scope after.
Verdict: **false**. Certificate: "In this position the knight on f6 is defended twice: by the pawn on g7 and by the queen on d8, whose diagonal through e7 is open."

*Example C — unverifiable (mate), schematic.*
Text: "White had a forced mate here." Claim: `mate` {side: white, in_moves: null, move_uci: null}, scope before.
The engine at the reference depth reports a large advantage for White but no mate score, and the same holds at the check depth.
Verdict: **unverifiable**, flagged borderline (depth-sensitive). Certificate: "At the fixed depth Stockfish finds no forced mate for White in this position, only a winning advantage; a mate longer than the search horizon cannot be excluded, so the claim is neither confirmed nor refuted." Had the text said "mate in 2", the claim would have been checkable exhaustively and judged true or false.

## 9. Execution, borderline verdicts and contests

9.1. **The code.** The tool is private (§14.3). Before any collection the organiser freezes the version that will run: this version is the one that counts for the edition, and the hash of its archive is published in the pre-registration (§5.1). Three properties hold for the code of every edition: every rule of the extraction and of the verification is justified by the definitions (`DEFINITIONS.md`); every rule is applied identically to every service (no rule, threshold or path of the code depends on which service wrote the text; what each service displays on screen is read through `bench/collect/conventions.py`); and the tool contains no code from any measured service, the organiser's included. A reader does not see the code. What a reader can check is each verdict, by hand, from its published certificate (§8.1); the draw, redone from the beacon value and the month file (§4.5); the chain of the journal (§6.9); and every contest with its outcome, published in full (§9.5).

9.2. **Execution.** The organiser runs the whole measurement with the single command `run-all`, which collects each service once (§6.5). The only manual actions of the collection are those of the assisted mode (§6.3). The reproducibility report, published with the results (§14.1), gives the hashes of the engine binary, of the calibration file, of the locked packages and of the code that ran; the beacon round used for the draw (§4.2); the result of the integrity check of the journal (§6.9); and every deviation (§5.3).

9.3. **Borderline verdicts.** Borderline verdicts (§8.5) keep the verifier's verdict at the reference depth. Their number is published for each service, split into two groups of reasons:

- **chess-reading reasons**: the claim is true only under the broad reading, or another reason about how the claim is read on the board (for example a pseudo-legal attack whose attacker is pinned);
- **engine-precision reasons**: an evaluation within 0.25 pawn of a bucket boundary; a result that changes between depth 20 and depth 26; two moves closer than the engine's resolution; a move inside the broad tolerance of the best move; a move played that loses less than the tolerance.

A verdict is counted under engine precision when every one of its reasons is a question of engine precision, and under chess reading otherwise.

9.4. **Contested verdicts.** From publication on, with no time limit, any vendor and any reader may contest an individual verdict with a reasoned complaint that names the claim and argues on the board (§13.2). The organiser examines every contest, whatever their number. A verdict is changed only if the contest shows, on the board or by an engine line at the reference settings (§8.6), that the certificate is wrong; otherwise the verifier's verdict stands. The decision and its justification are published (§9.5). The **verdicts in force** are the verifier's verdicts with these changes applied: at publication they are the verifier's verdicts (`verdicts.jsonl`); once a contest has changed a verdict, they form `verdicts_final.jsonl`. A changed verdict replaces the verifier's verdict in every figure, the scoring grid included (§12.5): the figures are recomputed from the verdicts in force, and the correction is published (§13.3). For the organiser's own service, no individual verdict is changed on a contest made by the organiser itself: the verdicts of that service change only through a corrected rule applied to every service (§9.6).

9.5. **Publication of the contests.** Every contest is published in full with its outcome, as soon as it is decided: the text of the contest, the organiser's answer with its justification, and the verdict, upheld or changed. This holds whether the verdict changes or not. For each service, the number of contests received, the number of verdicts changed and the number of verdicts upheld are published next to the service's figures and kept up to date after publication; at publication the three numbers are zero.

9.6. **Corrected rules.** When a contest, or any other reasoned complaint, shows that a **rule** of the verifier is wrong (a definition, a threshold, a reading applied to every claim of a kind), the rule is corrected for every service: the verification is re-run on every claim of the edition with the same engine and settings, and every figure is recomputed. The correction is published with its justification, recorded as a deviation (§5.3) and entered in the correction log (§13.3). A rule is never corrected for a single verdict or a single service.

9.7. **Error of the instrument.** The verifier's error is established by the validation material of the method: the motif calibration on the Lichess puzzle database (§10, `CALIBRATION.md`) and the extraction validation (§7.7, `EXTRACTION_VALIDATION.md`). Both are published with every edition as properties of the instrument (§12.4).

## 10. Calibration of the verifier

10.1. Before any measurement, the frozen verifier is calibrated against the public Lichess puzzle database (released into the public domain), whose puzzles carry theme labels assigned independently of this benchmark.

10.2. **Procedure.** Calibration runs on the day of the beacon round, on the code version whose hash was pre-registered, so that it cannot be tuned on the sample used. With the seed, the tool draws 100 puzzles per theme that maps to a claim type or motif (for example `fork` → fork, `pin` → pin, `skewer` → skewer, `discoveredAttack` → discovered attack, `doubleCheck` → double check, `capturingDefender` → removal of the defender, `deflection` → deflection, `attraction` → decoy, `trappedPiece` → trapped piece, `backRankMate` → back rank, `intermezzo` → zwischenzug, `xRayAttack` → x-ray, `interference` → interference, named mate themes → mate pattern, `hangingPiece` → hanging, `mateIn1`…`mateIn5` → mate; in the Lichess database `mateIn5` means a mate in five moves **or more**). The complete mapping is published in `CALIBRATION.md`. For each puzzle, the theme is stated as a claim about the solver's first three moves of the solution (the puzzle record starts with the opponent's move; a motif is credited when it appears on any of the solver's first three moves) and submitted to the verifier.

10.3. **Published results.** For each motif: the share of labelled puzzles the verifier judges true (agreement), with its 95 % interval; and, on a control set where the theme is not among the labels, the share the verifier judges true. Labels are not exhaustive — an unlabelled puzzle may still contain the motif — so the second figure is reported as information, not as an error rate.

10.4. **Consequence.** A motif is judged in an edition only if (a) its agreement (broad reading) is at least 80 % and (b) its **strict** reading fires on at most 20 % of a second control set made of puzzles labelled with **other** motif themes. Otherwise its claims are recorded as unverifiable, and the report says so. Reason for (b): a high agreement alone can come from a definition that fires everywhere; a definition that also fires on more than one puzzle in five labelled with a different motif does not tell that motif apart, so its "true" verdicts would credit texts for nothing. The strict reading is the one that counts, because a motif that holds only under the broad reading is not judged (`DEFINITIONS.md` §1). The threshold of rule (b) was set before the other-themes control set was measured, so that it could not be chosen to suit the results. The pin is the one exception to (a) and (b): its definition deliberately departs from the Lichess tagger (the move must create the pin, and a pinned pawn counts only when the pin wins something; `DEFINITIONS.md` §4), so the Lichess labels do not measure it. Pin claims are judged, and the pin's calibration figures are published like the others, so that the distance between its definition and the Lichess labels stays visible. Motifs without a puzzle theme (battery, overload) are reported as "not calibrated".

## 11. Coverage on the pooled reference

11.1. No service can be compared with a list of "all the motifs in the game", because no such list exists. Coverage is therefore measured against a **pooled reference**: for each moment, the union of the motifs that **any** measured service named correctly there.

11.2. A correct motif is identified by the triple (game, ply, motif name), the ply being that of the commented move; naming the same motif twice at the same moment counts once. The reference is built from the verdicts in force (§9.4).

11.3. Coverage depends on which services are measured: adding a strong service lowers everyone's coverage. Coverage is therefore comparable only within an edition.

## 12. Published metrics

12.1. Notation, for a service *s*, from the verdicts in force (§9.4): *T*, *F*, *U* = numbers of claims judged true, false, unverifiable; *X* = explanations (texts for one move) with at least one true or false claim; *X*<sub>F</sub> = those with at least one false claim; *T*<sub>m</sub>, *F*<sub>m</sub> = true and false claims of type `motif`; *M*<sub>s</sub> = set of correct motif triples (§11.2); *R* = pooled reference, the union of *M*<sub>s</sub> over all services, restricted to the games *s* reviewed; *K* = all claims produced by the extraction (§7.3–7.4), duplicates excepted (§7.6); *K*<sub>u</sub> = unusable claims; *K*<sub>d</sub> = disagreement claims; *K*<sub>k</sub> = kept claims; *K*<sub>i</sub> = kept claims of type interpretive. Only claims attached to the reviewed side's moves (§4.6) are counted.

12.2. **Figures, per service:**

| Figure | Formula |
|---|---|
| Precision | *T* / (*T* + *F*) |
| Share of explanations with at least one false claim | *X*<sub>F</sub> / *X* (judged explanations), also published over all non-empty texts |
| False-motif rate | *F*<sub>m</sub> / (*T*<sub>m</sub> + *F*<sub>m</sub>) |
| Coverage on the pooled reference | \|*M*<sub>s</sub>\| / \|*R*\| |
| Correct motifs named (distinct) | number of distinct motif names among the motif claims judged true |
| Share of unusable claims | \|*K*<sub>u</sub>\| / \|*K*\| |
| Share of disagreement claims | \|*K*<sub>d</sub>\| / \|*K*\| |
| Share of interpretive claims | \|*K*<sub>i</sub>\| / \|*K*<sub>k</sub>\| |
| Share of unverifiable claims | *U* / (*T* + *F* + *U*) |
| Collection route and mode | route 1, 2, 3 or 4; auto / assisted |

The claim key is the type plus the fields that identify the claim (position, pieces, squares, moves, numbers), as defined by `claim_key` in `bench/extract/concordance.py`. Each figure is shown with the number of games and claims behind it. A ratio whose denominator is zero is shown as "n/a", never as 0.

12.3. **Intervals.** The figures are those of the collection (§6.5). Every figure carries a **95 % interval computed by bootstrap over games**. For a service, the units are the games in which the service has at least one non-empty text or one claim; each resample draws as many games as there are units, with replacement and without strata. On each resample, the figure is recomputed from the counts summed over the drawn games; the pooled reference is computed once, from all the claims, and stays the same on every resample. A resample on which the figure's denominator is zero is set aside. The interval is formed by the 2.5th and 97.5th percentiles of the resampled values, interpolated linearly between order statistics. The number of resamples is the configuration value `bootstrap_resamples` (2,000 by default; the tool draws at least 2,000). Each figure has its own random generator, seeded with the integer given by the first 12 hexadecimal digits of the SHA-256 of `"<bootstrap_seed>|<service>|<passes>|<figure>"`, where `<passes>` is `1`, `<figure>` is the figure's name in `results.json`, and `bootstrap_seed` is a configuration value (20261119 by default); the intervals are therefore reproducible. A figure without a value carries no interval. `results.json` records the number of resamples, the seed, the resampling unit and the verdict file used.

12.4. Calibration results (§10) and the extraction validation (§7.7) are published alongside, as properties of the instrument (§9.7), together with each service's borderline counts (§9.3) and its numbers of contests received, of verdicts changed and of verdicts upheld, kept up to date after publication (§9.5).

12.5. **Scoring grid.** Alongside the figures of §12.2, the tool publishes for each service the raw measures of a scoring grid (`bench/analyse/grid.py`, written to `grid.json` for the raw measures, `grid.md` for the table and its notes, and `grid_details.json` for every shortfall case by case), computed, like every other figure, from the verdicts in force (§9.4), by the same rules for every service; the file names no service (what each service shows on screen is read through `bench/collect/conventions.py`). The grid gives raw measures only: turning a measure into a score out of 100, and weighting the criteria, is done by the reader from the published measures, so that anyone can re-weight without re-running anything (§1.5). Only games whose collection completed for the service are counted.

12.6. **Common unit.** Every loss, gap and label severity is expressed in **win-probability points** (0 to 100), by the Lichess conversion of the engine score: wp(*cp*) = 50 + 50 × (2 / (1 + e<sup>−0.00368208 × *cp*</sup>) − 1), with *cp* in centipawns from the stated side's point of view, capped at ±2,000. Reason: services use engines on different scales, and one pawn means little in a position already won (+8 against +9) and a lot in a balanced one (0 against +1); win-probability points treat both alike.

12.7. **Player mistake.** A move of the reviewed side (§4.6) is a **mistake** when it lowers that side's win probability by **at least 10 points** (the Lichess "mistake" threshold). The drop is wp(best move) − wp(move played), both scores from the **same** search (Stockfish 18, depth 20, with the depth-26 re-check of a decided game, `DEFINITIONS.md` §2). The same mistakes are used for every service, whether it comments them or not: this makes the volume of what each service says comparable, and no service is judged only on the moves it chose to comment. A mistake is **commented** when the service wrote a text for that move.

12.8. **Evaluation gaps.** I.3 and II.3 compare what a service says of the position with the engine, as a gap in win-probability points:

- a figure of evaluation ("an advantage of 2.1"): |wp(stated value) − wp(engine evaluation)|;
- a figure of loss ("you lose 1.3"): |wp(best − engine loss) − wp(best − stated loss)|, *best* being the engine score of the best move;
- an assessment in words: 0 if the engine evaluation lies in the band of the word, otherwise the gap to the nearest bound of the band. Bands, in pawns for the side named: winning ≥ +3; advantage ≥ +1; slight advantage +0.3 to +1.5; equal −1 to +1; slightly worse −1.5 to −0.3; worse ≤ −1; losing ≤ −3;
- a figure shown on screen (in win-probability points or in pawns, as the service displays it): |stated value − wp(engine score)|, before or after the move as the service shows it; the point of view (White's, or that of the side that moved) is the one that gives the service the smaller median gap.

Words and figures get the same treatment: a gap, not a true/false verdict.

12.9. **I. Richness: what the explanation teaches.** Only correct statements count.

| Criterion | Measure | Threshold and reason |
|---|---|---|
| I.1 Coverage | Sum of the drops of the commented mistakes / sum of the drops of all mistakes (%) | Weighted by the drop: leaving a blunder unexplained costs the reader more than leaving a small slip. |
| I.2 Right move | Per commented mistake: **0** if no better move is named; **50** if a better move is named (a best-move or better-move claim judged true, or a solution move shown on screen within 0.3 pawn of the engine's best move); **100** if, in addition, the punishing reply is named (a reply claim judged true), or a mate claim on the named move is judged true, or the text writes a legal line, after the named move or after the move played, whose first two moves are each within 0.3 pawn of the engine's best move. Mean over the commented mistakes (0 to 100). | 0.3 pawn: the usual gap between two good moves. Two moves checked: a legal but poor line teaches a wrong idea; checking further would mostly measure the engine's horizon, not the explanation. A true mate on the named move justifies it by itself. |
| I.3 Cost | Share of commented mistakes for which at least one evaluation given at that move (figure in the text, figure on screen, or assessment in words) is within **5 points** of the engine (§12.8) | 5 points: about the difference between "slightly better" and "better" in a balanced position; a finer tolerance would reward engine noise. |
| I.4 Board facts | Share of commented mistakes with at least one statement judged true about the board (material, a hanging piece, a threat, a check…), engine moves (best move, better move, reply), motifs and evaluations excluded | This is the "why" of the mistake; engine moves are counted in I.2, motifs in I.5, evaluations in I.3. |
| I.5 Tactics | Tactics named / tactics present at the player's mistakes (%) | "Present" = found, in the move played, the engine's best move or the engine's reply, by a motif detector that passes the calibration gate (§10.4: at least 80 % of the labelled puzzles found, at most 20 % strict false alarms on puzzles of other themes), strict reading only. One tactic = one move: when a move carries several motifs, naming one is enough, but a mate must be named as a mate (naming the mate pattern is optional). A tactic is named when the text names it or when a motif claim about that move is judged true. Read on all the mistakes, commented or not (an uncommented mistake names nothing); the same ratio on the moments the service commented is published as a secondary figure, since its base depends on the service. |

12.10. **II. Accuracy: can the reader trust it.**

| Criterion | Measure | Threshold and reason |
|---|---|---|
| II.1 Precision | Statements judged true / statements judged true or false (%), evaluations excepted | Published for information, **not scored**: it counts the same errors as II.2 and rewards saying little. Always shown next to the volume (§12.11). |
| II.2 Errors | Statements judged false on every commented move (moves, facts, motifs; evaluations excepted, they are II.3), plus solution moves shown on screen more than 0.3 pawn below the engine's best move, per game collected | Every commented move and not only the mistakes: restricted to the mistakes, the criterion gives 0 to 0.3 errors per game for every service and does not tell services apart. |
| II.3 Fidelity | Median gap (§12.8), in win-probability points, between what the service says of the position (figures in the text, figures on screen, assessments in words) and Stockfish 18 at depth 20 | The median, because a few decided positions where the scales saturate must not dominate. |
| II.4 Labels | Share of the severity labels shown on commented moves whose class matches the real loss, with **one class of tolerance**, under **either** convention: win-probability drop (below 5: no fault; 5 to 10: inaccuracy; 10 to 15: mistake; 15 or more: blunder) or pawns lost (below 0.2; 0.2 to 0.5; 0.5 to 1.5; 1.5 or more; a comparison that involves a mate is in the top class) | Either convention: each service labels by its own logic; judging all of them by one convention would penalise a choice, not an error. Positive labels ("good", "best", "great"…) are in the no-fault class; the label words recognised are listed in `LABEL_CLASS`. |

12.11. **Volume**, published next to the grid and not scored: the mistakes left silent; the tactics missed (present and not named, §12.9 I.5); the statements judged; and the **analytical statements**, i.e. the statements judged at the player's mistakes that add something to the bare description of the move played or of the engine's move, with how many of them are false. Not analytical: naming the engine's best move, a better move or the opponent's reply with nothing else; restating the move played (a capture, check or mate that its own notation shows, the piece standing on the square it just moved to). The count of false ones keeps a service that stamps "the best move is X" on every move from passing for a rich one. The published table shows the volume first and precision last: a service can be flawless by saying little.

## 13. Vendors' records, contests and corrections

13.1. **The vendor's record.** Nothing is sent to a vendor before publication: no vendor sees its own results, or those of another service, before they are public. On the day of publication, each vendor receives one message with its record: the figures of its service, and every sentence judged false, with its certificate. The message says where the whole published evidence is downloaded (§14.1) and where a contest is sent. The organiser's own service is published on the same day as every other service.

13.2. **Contests.** From publication on, with no time limit, any vendor and any reader may send:

- **reasoned contests of verdicts**, each naming the claim and explaining on the board why the verdict is wrong; the organiser examines every one, and each is published in full with its outcome (§9.4, §9.5);
- **reasoned complaints about a rule** (a definition, a threshold, a reading applied to every claim of a kind); a rule shown to be wrong is corrected for every service (§9.6);
- **reports of collection defects** (the text recorded differs from what the service displays, the game did not reach the service unchanged, a technical incident); these are examined by the organiser, which may exclude the affected explanations; the decision is published with its reason; no re-collection takes place, each service being collected once per edition (§6.5).

A vendor may also send, at any time, a **statement** of up to 300 words, published unedited next to the service's results, with its date.

13.3. **Public corrections.** When a contest changes a verdict, when a rule is corrected or when explanations are excluded, the published figures are corrected publicly. The page of the results carries a dated **correction log**: for each correction, its date, what changed, why, and the old and the new value of every figure affected. The corrected data files are published alongside the original ones, which stay downloadable. At publication the correction log is empty.

13.4. Silence is not taken as agreement: a service for which no contest has arrived is shown as it is ("no contest received").

## 14. Publication

14.1. **Public**: this protocol and `DEFINITIONS.md` in the applied versions; the pre-registration and its hash; the hash of the version of the tool that ran (§9.1); the beacon round and the draw result (list of games, sides and selection hashes); the raw texts and captures (personal data masked; §14.6 for the services whose terms forbid reproducing their outputs); every claim, verdict and certificate; the unusable claims with reasons; the borderline counts per service (§9.3); every contest with its outcome, and the counts per service (§9.5); the corrected rules, with their justifications (§9.6); the correction log and the corrected data files, alongside the original ones (§13.3); the statistics with intervals; the calibration results and the extraction validation; the reproducibility report (§9.2); the hash of the last journal event and the journal; the deviations; the vendors' statements; the vendors' comments on the pre-registration and their answers (§5.2); for each service, the free offer used (no account or free account) or the plan decided (§6.7); the direct costs, with every amount (§2.1); the services not measured, each with its reason (§3.4, §3.5, §6.7).

14.2. **Private**: the code of the tool, including the verifier and the extraction prompts, whose hashes are public (§14.3); the screen recordings of assisted sessions (kept by the organiser); account credentials and payment details.

14.3. **Why the tool is private.** A public verifier would be a free filter that any LLM-based service could plug into its product to remove its own errors before display, which would measure the filter rather than the services and make the next edition meaningless. The hash of the version that ran is published in the pre-registration (§9.1). Trust then rests on the published certificates — each verdict can be re-checked by hand without the tool —, on the reproducible draw, on the chained journal and on the contests open to everyone after publication, with public, dated corrections. What this leaves uncovered is stated in §15.1.

14.4. **Head of every publication.** Every publication of the results states, at its head: that the organiser operates one of the measured services, which it names, and conducted the measurement itself; and how to verify each figure, that is, where the published evidence is downloaded and how a verdict is re-checked by hand from its certificate, on a board and with the public engine at the published settings; and where a contest is sent (§13.2).

14.5. **Publisher.** The organiser publishes the results, the dataset and any paper, whatever the results are, including results unfavourable to its own service.

14.6. **Texts not reproduced.** Where the terms of a service forbid reproducing its outputs, the texts collected from that service, the quotations taken from them and its captures are not published; the pre-registration names these services. Everything else is published for them as for the others: the figures and, for each claim, its type and identifying fields (position, pieces, squares, moves, numbers), its verdict and its certificate. For such a service a reader can re-check every verdict on the board, but not that the service wrote the sentence. The vendor receives its full record, texts included (§13.1), and can contest it (§13.2).

## 15. Limitations and known biases

15.1. **The organiser is judge and party.** The organiser designs the method, runs it, decides the contests, and operates one of the measured services. Mitigations: the three safeguards of §2.4 (the published evidence, with which every verdict can be re-checked by hand; the contests open to everyone after publication, every contest being published in full with its outcome and every correction being public and dated; the borderline verdicts counted apart); the draw from a public beacon; the pre-registration, dated and published with its hash before any collection; the same rules for every service, and no code of any measured service in the tool, the organiser's included; a corrected rule applied to every service; no verdict of the organiser's own service changed on its own contest. Residual risk: the choice of claim types and motifs, and the drafting of definitions, may favour the kind of explanation that the organiser's service writes; the tool is private, so the run itself cannot be replayed by anyone else, and only the verdicts can be re-checked, one by one; the organiser developed its service knowing the method; the vendors did not see their results before publication, so that an error a vendor would have pointed out is published as it stands, is corrected only after a contest, and a reader of the first figures may never read the correction; and the organiser itself decides each contest, the reader's only check on that decision being the contest published in full.

15.2. **Services change.** Results describe the services as observed during the collection window, in the recorded route and language. A model update a week later may change them. Dates are published with every figure.

15.3. **Non-determinism.** A service built on a language model may give another text for the same game at another date. The figures describe the texts collected, published with their date; the stability of a service over time is not measured. The extractors run at temperature 0, but even so their outputs are not guaranteed identical; the two-vendor agreement rule limits the effect.

15.4. **Free vs paid.** The figures hold for the free offer of each service at the date of collection, not for its paid plans. A service measured on a plan decided in the pre-registration is published with the mention of that plan (§6.7).

15.5. **Replayed games.** Routes 2 and 3 replay a game on the service, and route 4 replays it on Lichess between two BOT accounts; the service may treat it differently from a game its user actually played (clock data, ratings, opponent profile are absent or different).

15.6. **Extraction.** Texts that are hard to parse — long, allusive, in poor grammar — produce more unusable claims, and a gross error about the board can become "unusable" rather than "false" (§7.5). Grouped reports not attached to moves may be harder to align.

15.7. **Engine horizon.** At a fixed depth, some claims cannot be settled; they are unverifiable or borderline, not forced into a verdict.

15.8. **Corpus.** Lichess games between 800 and 2399 in blitz and rapid; no classical, bullet, master-level or over-the-board games. Results may not transfer.

15.9. **Language.** Texts are collected in English where possible; a service may be stronger in another language.

## 16. Changelog policy

16.1. The protocol is versioned (major.minor.patch). A major change alters what is measured or how a figure is computed; a minor change adds a figure, a claim type or a service class; a patch corrects wording without changing any measurement.

16.2. Each edition names the protocol version and the `DEFINITIONS.md` version it applies, and the hash of each. No change is made during an edition; necessary departures are deviations (§5.3).

16.3. Every change between editions is listed in a dated changelog with its rationale, including comments received from vendors and how they were answered. Figures from editions with different major versions are not presented as a time series.

---

## Appendix A — Operator's confidentiality declaration (template)

I, the undersigned, [full name], acting as operator for edition [edition id] of the explanation reliability benchmark, declare that:

1. I will not disclose, copy, publish or use for any purpose other than this benchmark the code of the tool, its extraction prompts, the intermediate results, the vendors' results before publication, or any credential entrusted to me.
2. I will not transmit any of this material to a vendor, a measured service or any third party, during or after the edition.
3. I will keep this material only on the devices used for the benchmark and will delete it, or return it to the organiser, at the end of the edition.
4. These obligations survive the end of my role without time limit, except for material that the protocol makes public.

Place, date, signature.

## Appendix C — Development extensions of the corpus (not for an edition)

These rules serve development runs; they do not replace §4.4 and §4.7 and apply to no edition without a new pre-registration.

C.1. **Same corpus, another collection** (`py -m bench fork-run --from <run> --service <id>`). A new run reuses `corpus.jsonl` and `moments.jsonl` of an existing run byte for byte; their sha256 are checked and journalled (`forked_from`). Used to collect the same games in another UI language (the service id with a language suffix, `<service>-fr`).

C.2. **Extended corpus** (`py -m bench draw-split --config configs/dev-elargi.json`). Four rating bands (under 1200, 1200-1599, 1600-1999, 2000 and above; BOTH players in the band) x three speeds (blitz, rapid, classical, computed as in §4.4) x presence of an endgame. A game **reaches an endgame** if, at some point of its main line, the board holds at most 6 pieces other than pawns and kings, both sides together. In each cell the *n* games with the smallest `sha256(seed_bytes || game_id)` are kept (the rule of §4.5): 3 per cell in blitz and rapid, 2 in classical, 64 games. The database month is fixed in the configuration BEFORE the draw.
