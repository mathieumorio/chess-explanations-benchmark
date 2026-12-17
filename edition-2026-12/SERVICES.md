# Scope of services

Classification of chess services against the scope rule of `PROTOCOL.en.md` §3, with the entry route and the collection mode planned for each. Source: review of the terms of use and public pages of each service; the page read and its access date are given for every service in §0.2, §0.3 and §0.4. Services examined: this document covers every service examined, namely the services reviewed in §0 and a survey of 150 chess services listed between 30 August and 23 November 2026; each appears in one class below, and those that lack the features the benchmark needs are listed in §3 with the missing feature. In total, 151 services: 21 measurable (§1), 2 to confirm (§2), 128 looked at and excluded (§3).

> **Every quotation and paraphrase of a service's terms below MUST be re-read on the live page, and its URL and access date recorded, before the pre-registration is published.** Terms change; this table is a working state, not a finding. The list that applies to an edition is the one frozen in its pre-registration.

Legend
- **Route** (PROTOCOL §3.3, fixed order): **1** = import (PGN paste or file, game URL); **2** = local two-player mode replayed by the tool; **3** = two accounts opened on the service itself, held by two different operators, unrated friendly game; **4** = replay on Lichess between two BOT accounts held by the organiser, for a service that reads only the games of a linked Lichess username (config route `replay_two_accounts`, mode `auto`).
- **Mode** (PROTOCOL §6.1): **auto** = automated collection; **assisted** = assisted manual collection (the service's terms explicitly forbid automated access, or caution applies until the terms are read).
- **Offer** (PROTOCOL §6.7): every service is measured on its free offer, with a free account where the service requires one to give its written explanations. A service that gives a written explanation of the drawn game only on a paid plan is published as "not measured in this edition: written explanations reserved for a paid plan", unless the pre-registration decides a plan for that service.
- "To confirm" in the notes means the point MUST be settled on the live service before pre-registration; if it fails, the service moves to the relevant class below.

## 0. Collection status per service (development runs, not conforming to the protocol)

Development collections on games of the development corpus (game `wsj1gi6x`,
Black reviewed; then `fcdpy9nh`, White reviewed) and in per-service development
runs (local, never published). One game at a time, one browser, human pace
(2–6 s seeded pauses). Every figure below comes from those runs'
`journal.jsonl` / `explanations.jsonl`; each terms page read is saved with its
URL and access time.

### 0.1 Status table

| Service | Mode | Collected | Cause if not | Time per game | What collection needs |
|---|---|---|---|---|---|
| ChessPivot | auto | **yes** (development runs) | — | — | — |
| Lumichess | auto | **yes** (26/26 Black moves; 40/40 White moves) | — | 174 s (26 moves), 267 s (40 moves); ~40 requests | Nothing for the free per-move comment. The longer "Explain" text needs a free account (2 a week free); it is in scope (§4.1) |
| ScanChess | auto | **yes**, free account, signed in (1 and 2 turning points on the two development games) | — | 57 s and 66 s for the review itself (engine runs in the browser); one AI explanation per game, within the free allowance | A free account, signed in. Per game, ONE "AI coach explanation" is asked from the free allowance of AI explanations (pricing page read on 2026-12-17: two a week on the Free plan, five a day during the 7-day Pro trial that the service starts without a card on a new account's first game review, once per person; beyond it an explanation costs one credit); asking again for the same game is free. When no free explanation is left the collector stops and resumes later; no credit is ever spent, the sign-up credits included. The days of the collection that fall in the trial and those that fall on the Free plan are published |
| Chessdock | auto (game link) | **yes** (7 and 9 texts: mistakes only) | — | 71 s (cached review) and 151 s (fresh); 18–23 requests | Nothing for the free tool, but 3–4 mistakes per game are "Locked" without a free account (2 of them on the reviewed side in game 1): account recommended for full coverage |
| Chessigma | auto | **yes**, free per-move verdict, guest session (§0.3) | in a browser that carries the automation flag, the analysis of a fresh import freezes; collection uses an ordinary Chrome without that flag | ~20 s of in-page analysis per import | Nothing for the free verdict, which is what is measured; the detailed "Explain" text is paid, collected only if the pre-registration decides a plan for this service (PROTOCOL §6.7) |
| Chessy (iOS, Elazar Stefansky) | — | not tried | chat coach on the games of a linked Chess.com/Lichess account, no PGN import (§0.4) | — | To confirm (§2): the service accepts a game replayed on Lichess (route 4) |
| Chessflare | auto | signed in: **no written text** on an imported game (§0.3); **no replayed game reaches it** | the PGN import gives a board without text; the written summary covers only games synced from a linked account, and the synchronisation asks Lichess only for the RATED games of that account (request observed on 2026-12-17: `…api/games/user/<user>?…&rated=true&…`) | — | Not collected: a replayed game is casual, and rated games between two accounts of the same holder are not played (not measurable on the drawn corpus, §3) |
| Chessvia | auto | signed in: per-move label, **no per-move prose** for free (§0.3) | per-move written explanations are on paid plans | — | Measured on the free offer (free account). Per-move written explanations are reserved for a paid plan: collected only if the pre-registration decides a plan for this service (PROTOCOL §6.7) |
| Sensei Chess | auto (route 4) | **yes**, free account: the replayed casual game is listed and analysed (observed on 2026-12-17, two games) | — | — | A free account, signed in, with the organiser's first BOT account linked as Lichess username; the game is replayed on Lichess first (`scripts/lichess_replay.py`). The free allowance is the coach's paragraphs for one game a day ("Daily Limit Reached" notice, observed on 2026-12-17): the collector stops there and resumes another day, and never uses the "Watch Ad for More" button |
| DecodeChess | auto | **yes**, free account, 1 decode a day (§0.3) | terms §7: an account is required to use the services | one game a day | The account, signed in; clause on outputs for legal review |
| Take Take Take | auto | free account (web, taketaketake.com): **no game reaches it** | account required (terms §3.2); games come only from a connected Lichess account, and the service refuses a Lichess BOT account ("You cannot connect this type of account") | — | Not collected: a replayed game is played between Lichess BOT accounts, which the service does not accept (not measurable on the drawn corpus, §3) |
| ChessAgine | auto (self-hosted) | not tried | open source (`jalpp/chessagineweb`, AGPL-3.0; the `jalpp/chessagine` URL returns 404); a local instance needs an LLM API key and a build | — | Choose the LLM provider and put its key in `.env` |
| Chess.com | assisted | not tried | account needed for Game Review | — | Account in the operator's name |
| ChessMind AI | assisted | not tried | terms forbid automation AND "benchmarking" (see 0.2) | — | Legal review / written permission BEFORE any collection, even by hand |
| Chessalyz.ai | assisted | not tried | terms forbid "automated or scripted access"; plans are per account holder | — | Account in the operator's name |
| ChessDNA | assisted | not tried | terms forbid scraping; site moved to chessdna.app | — | Account in the operator's name (if the review needs one) |
| Chessiro | assisted | not tried | terms forbid "collect data ... without permission"; home shows only "Sign in" | — | Account; legal review of the clause (permission may be needed) |
| Duolingo Chess | assisted (route 3) | not tried | app only; two accounts, two people | — | Two accounts, two people, phone or emulator |
| IQChess | assisted (route 3) | not tried | iqchess.com is a parked page; the service is an iOS app ("IQChess Pro") | — | Two accounts, two people, an iPhone |
| Chess Coach (app) | assisted | not tried | Android app only | — | Android device or emulator with the app installed |
| Assisted procedure | — | **yes** (rehearsal, stand-in Lumichess) | — | 193.5 s robot for 52 half-moves; 3–5 min for a person | See `bench/collect/ASSISTED.md` |

Summary: of the 11 services allowed in automated mode, **7 take the drawn game
and return checkable written text** in development runs: ChessPivot, Lumichess,
Chessdock and Chessigma without an account; ScanChess with a free account (one AI
explanation per game, within the free allowance); DecodeChess with a free account (one game a day); Sensei
Chess with a free account, on the game replayed on Lichess (route 4). Chessflare
and Chessvia give no free per-move written text on an imported game. Chessflare
and Take Take Take read only the games of a linked Lichess account and do not
accept the replayed game (Chessflare reads only rated games, Take Take Take
refuses a BOT account), so the drawn game cannot reach them (§3); ChessAgine
needs a self-hosted setup. The 9 assisted services all need an account, a
device or permission.

Notes on what each automated collector takes (details in each module's doc):
- Lumichess: the VISIBLE coach bubble only. The page also holds hidden panels
  with a different wording of the same move, which do not match the captures;
  the collector reads what the user sees, and captures and texts are compared
  to check it.
- ScanChess: signed in, after choosing the reviewed side ("I played"), one "AI
  coach explanation" is asked for the game. The text collected for each turning
  point of the reviewed side ("Where the game turned") is the coach's three
  paragraphs ("What happened", "Why it hurt", "Better was"); the grade word, the
  win-chance line, the phase and the one-sentence text shown before the coach go
  to metadata. Other moves have no text.
- Sensei Chess: the game replayed on Lichess is found in the service's list. For
  each "critical position" of the reviewed side, the text collected is the
  coach's paragraphs ("WHAT HAPPENED", "WHY IT'S BETTER", "KEY PRINCIPLE"),
  obtained with the page's "Explain positions" button; the classification word
  is the grade. Moves that are not critical positions have no text. Collector:
  `bench/collect/sensei.py`.
- Chessdock: entered by the Lichess game link (it takes no PGN); reads the
  reason of each unlocked mistake after "View solution".
- When imported by PGN, Lumichess writes from White's point of view ("Your
  opponent…" on Black's moves); the import offers no side choice. To weigh
  when comparing services.

### 0.2 Terms read (access date of each page in the second column)

| Service | Page (accessed 2026-11-20) | Relevant extract | Mode retained |
|---|---|---|---|
| Chess.com | chess.com/legal/user-agreement (last updated 25 March 2026) | "You may not use automated or artificial intelligence (AI) tools to access, scan, scrape, data mine…"; "use any robot, spider, site search/retrieval application, or other manual or automatic device…" | assisted |
| ChessMind AI | chessmind.ai/termsofuse (24 October 2025) | "you will not access the Services through automated or non-human means"; "Use the Services as part of any effort to compete with us, for competitive intelligence, **benchmarking**…" | assisted + legal review (benchmarking clause) |
| Chessflare | chessflare.com/terms-of-service (1 September 2026) | no clause on automated access; "not disrupt the proper functioning of the service (spam, overload, malware)" | auto (account) |
| Lumichess | lumichess.com/terms (12 September 2026) | "You can analyse games without an account"; "Break, overload, **scrape at scale**…"; "build a competing dataset or model… without our written permission" | auto, one game at a time |
| Chessalyz.ai | chessalyz.ai/terms (11/19/2026) | "Automated or scripted access, sharing one account between several people… is not fair usage"; "To spam, phish, pharm, pretext, spider, crawl, or scrape" | assisted |
| ChessDNA | chessdna.app/terms (22 June 2026) | "Copy, scrape, mass-download, resell… the Service or its content except as expressly allowed" | assisted |
| Chessiro | chessiro.com/terms (April 2026) | "Scrape or collect data from the platform without permission" | assisted + legal review |
| ChessAgine | github.com/jalpp/chessagineweb (AGPL-3.0) | open source; self-hosting allowed by the licence | auto (self-hosted) |
| Duolingo | duolingo.com/terms | "You may not use any data mining, robots, scraping, or similar data gathering or extraction methods" | assisted (route 3) |
| Chessvia | chessvia.ai/terms-of-service (7 September 2025) | no clause on automated access found | auto (account) |
| Sensei Chess | senseichess.com/terms (6 January 2026) | no clause on automated access; "All generated content… are the intellectual property of Sensei Chess" | auto (account) |
| Chessdock | chessdock.com/terms (11 November 2025) | no clause on automated access; "Attempt to reverse-engineer, disrupt, or damage the platform"; reuse of content needs permission (§6) | auto |
| IQChess | iqchess.com → parked "lander" page | no terms on the web; iOS app | assisted (route 3) |
| DecodeChess | decodechess.com/terms-of-service | §7 account required; §14 "no right… to copy, reproduce… any of the DecodeChess Content" | auto (account) + legal review |
| ScanChess | scanchess.com/terms (13 October 2026) | "Make excessive automated requests or circumvent the credit and billing mechanisms" | auto, one game at a time |
| Take Take Take | taketaketake.com/terms (9 November 2026) | §3.2 "You must create an account"; no clause on automated access | auto (account) |
| Chessigma | chessigma.com/tos (2 October 2026) | "Scrape or harvest data at a rate that burdens our infrastructure" | auto |
| Chess Coach (app) | terms not read (app-store page not fetched) | — | assisted (by caution, §1 #12) |

### 0.3 Free access (public pages accessed 2026-11-21; Chessigma's guest route checked 2026-11-22)

Public pages (home, pricing, FAQ, terms), plus a free account where the row says "signed in". "Inferred" =
not stated on a page. What matters for a run on the drawn corpus is whether a FREE route takes the
drawn game (PGN or game link) and returns a WRITTEN text per move.

| Service | Free route for the drawn game | Free limit | Consequence for a free dev run | Source |
|---|---|---|---|---|
| Chessflare | free account (signed in). The PGN import ("Analyze a PGN game", /tools/analysis) opens a Stockfish board with an opening explorer and NO written text; the coach-style "Game summary" only covers games SYNCED from a connected Chess.com/Lichess account (counter 0/25); the synchronisation asks Lichess only for the rated games of the linked account (observed on 2026-12-17) | 25 game summaries | the replayed game, which is casual, cannot reach it: not measurable on the drawn corpus (§3) | app.chessflare.com/tools/analysis, /<user>/games |
| Chessvia (Chessy) | free account (signed in), PGN paste on /analyze, perspective chosen (White/Black). Free review = per-move LABEL + best move + engine lines (tab Analysis), no prose; the "AI Overview" (written summary of phases and key moments, not per move) is limited to 1 a day ("Daily Overview Limit Reached"); per-move written explanations are on paid plans (pricing) | 1 AI overview a day | per-move prose needs a paid plan (Silver $5.75/month, 7-day trial) | chessvia.ai/analyze/<id>, /pricing |
| Sensei Chess | free account, games only from a LINKED Chess.com/Lichess username (last 100); no PGN. A casual game replayed on Lichess between two BOT accounts is listed and analysed (observed on 2026-12-17, two games) | the coach's paragraphs for **one game a day** (notice on the game page: "You have reached your daily limit of 1 Crucial Position Insights. Your limit will reset tomorrow", observed on 2026-12-17); more against watching an advertisement or subscribing, neither of which is used | measured (free account, route 4): 32 games = 32 days, one game a day | senseichess.com/faq, /subscribe/products; senseichess.com/games/<id> |
| DecodeChess | free account, PGN paste (collector `bench/collect/decodechess.py`) | **1 decode a day** (seen: "You've used your daily quota of free decodes"); credits from $15 | one decode a day: as many days as games | decodechess.com/pricing-plans; app.decodechess.com |
| Chessigma | **guest session, no account, ordinary Chrome without the automation flag.** A returning guest is redirected to the dashboard; import = Games > "Import games" > "Import PGN" (no name field); the list names a game by its BLACK player; "Analyze" opens it. **In a browser that carries the automation flag the in-page analysis of a fresh import FREEZES** (game page with no moves, then the page stops answering); an ordinary Chrome analyses it in ~20 s. Per move the coach balloon gives a FREE short verdict + better move ("A small inaccuracy. Bg7 was the way to go.") and an "Explain" button whose detailed text is PAID (countdown "Explain (13:58:35)" once the free trial is used). Measured: the free verdict, reviewed player's moves only. Not measured: Explain (paid), the opponent's moves, the review summary panels | free verdicts; Explain paid | measured (free) | chessigma.com, dashboard?tab=games |
| MyChessPlan | Chess.com username only | grouped report | not per move → excluded (§3) | mychessplan.com/sample-report |
| Chessy (iOS, other publisher) | linked username only | — | no import of a supplied game | apps.apple.com id6761496636 |
| BetterChess | free `/review`: one turning point, one line; coach is spoken, during live games | 1 coached game a week | not a per-move written text of a supplied game; terms forbid scraping (§7a) | betterchess.co/review, /terms |
| BlackBox Chess | no account, 10 games | grouped report; moves listed with their cost, no written explanation | out of scope | blackboxchess.app/report/… |
| CircleChess (Caissa) | app account; games from a linked Chess.com/Lichess account, or an uploaded over-the-board scoresheet | not stated | the scoresheet upload is the import route (§0.4) | apps.apple.com id6743388978 |

**ChessAgine** (clone `cache/chessagine`, commit a8a38b2a, 2026-10-25, no tag): builds locally without
a key (`npm install`, not `npm ci`; dummy `MONGODB_URI`), but serves nothing without Clerk auth keys,
needs an OpenRouter key (`AGINE_KEY`) and the author's private `@preset/chessagine` and hosted MCP
server. Its game review gives LABELS only (no LLM); written text exists only as a chat answer to a
question asked on each move (≈ 5-20k input tokens per answer). It is measured on a self-hosted
instance of the published version, with the version recorded (§1); the LLM provider and the per-move
question wording are fixed in advance.

So, on FREE access, the services that can take the drawn game and return checkable written text are
ChessPivot, Lumichess, Chessdock and Chessigma (no account), ScanChess (account, one AI explanation per game within the free allowance),
DecodeChess (account, 1 game a day) and Sensei Chess (account, game replayed on Lichess, route 4).
Chessflare, tried signed in, gives written feedback only on rated games synced from a linked account. The other
"account" services need a paid plan, read only the games of a linked account that the replayed game cannot
enter, or produce no written per-move text.

### 0.4 Feature checks (2026-12-01)

Public sources only: official pages, manuals, app-store listings, source code of open-source services; no account, no sign-in. The question checked: does the service write, automatically, a text explaining the moves of a game the user supplies, and by which route does the game reach it.

| Service | Finding | Source | Accessed |
|---|---|---|---|
| Aimchess | Analysis of the games of linked Chess.com/Lichess/Chess24 accounts, in aggregate: "analyze your games in aggregate and give you generalizable guidance"; six-skill report, lessons. No per-move text, no PGN import | aimchess.com | 2026-12-01 |
| Chess Assistant / Aquarium 2026 (ChessOK) | Chess Assistant manual §5.5.4 "Game analysis": "When the analysis is finished, the program annotates the game" with marks (!, ?!, ?, ??), evaluations, variations, novelty references and reference games. Aquarium 2026 manual: comments are entered in the annotation editor; no automatic text | chessok.com/manuals/manuals/ca_en.pdf; shop.chessok.com/manuals/manuals/Aquarium.pdf; shop.chessok.com product 1007 | 2026-12-01 |
| ChessBase | Tactical Analysis: games "annotated with variations, text, diagrams and commentary symbols", covering threats, mistakes and "weak moves which were not played (why can I not take the piece?)"; described as "natural language comments" at the moments it selects, not every move | help.chessbase.com/cbase/14/eng/tactical_analysis.htm; en.chessbase.com/post/chessbase-26-tips-for-beginners-part-9-tactical-analysis; en.chessbase.com/newsroom/post/chessbase14-tactical-analysis | 2026-12-01 |
| ChessCompass | Free review, no account ("a few games an hour"): paste a Chess.com/Lichess link or a PGN; "the coach explains each of your moves and what was better", "in plain words"; covers what a move "does, threatens or allows". English only, beta. Terms page: 404 | chesscompass.com; chesscompass.com/review | 2026-12-01 |
| Chessflare | "Your AI coach explains the ideas behind the moves"; Chess.com/Lichess accounts are connected "to sync your games"; PGN import goes to a repertoire editor. Signed-in check (§0.3): the written summary covers only synced games | chessflare.com | 2026-12-01 |
| Chesskit | Open source. Per move: "<move> is a mistake" (label) and "<move> was the best move"; README features: engine evaluation, "Moves classification (Brilliant, Great, Good, Mistake, Blunder, ...)". No written explanation | github.com/GuillaumeSD/Chesskit (README; src/sections/analysis/panelBody/analysisTab/moveInfo.tsx) | 2026-12-01 |
| Chessly | Membership: courses, "Move explanations" (in courses), drills, "Our Chess AI: Levi"; "A few features (like engine analysis and Levi) are still on the way". No import or review of the user's games | chessly.com | 2026-12-01 |
| Chessy (iOS, Elazar Stefansky) | "Connect your Chess.com or Lichess account, and your coach knows every game you've played"; chat coach, "Ask anything, in plain English"; no PGN import | apps.apple.com/app/id6761496636 | 2026-12-01 |
| CircleChess | "Instant computer analysis after every game: where it went wrong, what the stronger move was, and why it was stronger"; "You can also upload your over-the-board scoresheets and get the same analysis"; games also from linked Chess.com/Lichess accounts | apps.apple.com/app/id6743388978; chessbase.in/news/CircleChess-Introduces-AI-Chess-Coach-made-in-India | 2026-12-01 |
| Fritz 21 | "Full analysis … produces a complete analysis of one or several games … including variations, textual commentary"; in "verbose" mode the annotation includes "commentary in natural language" (examples "This throws away the game", "Black must return material"), at selected moves | books.chessbase.com/perma/c/6a071f1b6e1cf675a541e3a9 (Fritz 21 Handbook); help.chessbase.com/fritz/15/eng/000017.htm | 2026-12-01 |
| HIARCS Chess Explorer Pro | Analyse Game annotates "with chess symbols to indicate where blunders, poor, dubious, interesting and good moves are found", adds variations, evaluation and depth; comments are user-entered. v1.6 (November 2026) lists no text commentary | hiarcs.com/hce-manual/pc/Analysegame1.html; hiarcs.com/chess-explorer-pro.html | 2026-12-01 |
| Lichess | Computer analysis comment per move is built by `Advice.makeComment`: "(eval → eval) Inaccuracy. Bd7 was best." (judgement + best move); mate cases use fixed phrases ("Checkmate is now unavoidable"). No written explanation | github.com/lichess-org/lila, modules/tree/src/main/Advice.scala | 2026-12-01 |
| Maia Chess | Open-source front end of maiachess.com. Import by PGN paste or Lichess study link (`CustomAnalysisModal`), guest account. For each position, `describePosition` writes a templated text on the candidate moves: outcome ("gives a winning advantage"), human findability by rating ("hard for human players to find"), tempting blunders ("It is easy to go astray with tempting blunders like …") | github.com/CSSLab/maia-platform-frontend (src/hooks/useAnalysisController/useDescriptionGenerator.ts, useBoardDescription.ts) | 2026-12-01 |
| Noctie.ai | Each move gets a grade with a fixed phrase per grade ("A clever move, and the best one.", "A natural move, but not the best.", "The opponent can exploit this move."); imported Chess.com/Lichess games feed puzzles. A user reports it "shows evaluations and lines, but without any verbal explanation" | noctie.ai; noctie.ai/pricing; chess.com/forum/view/chess-equipment/noctie-ai-how-do-you-learn-without-move-explanations | 2026-12-01 |
| Sensei Chess | "Sensei is built around direct Chess.com and Lichess integration"; PGN import: "No". "Get Insights" gives a summary, recommendations and "move-by-move detail" on games of a linked username | senseichess.com/faq | 2026-12-01 |
| Shredder Chess | "After each game Shredder can analyze your game and give a better line whenever the played move wasn't optimal"; comments are user-entered | shredderchess.com/chess-software/shredder13.html | 2026-12-01 |
| WintrChess | "A website that analyses Chess games with move classifications"; the contributing guide lists "Explanations on Chess moves, like Chess.com's coach" as a roadmap item not built | github.com/WintrCat/wintrchess (README; docs/contributing.md) | 2026-12-01 |

## 1. Measurable (21)

| # | Service | Route | Mode | Notes |
|---|---|---|---|---|
| 1 | ChessPivot | 1 | auto | Operated by the organiser (PROTOCOL §15.1). |
| 2 | Chess.com (Game Review) | 1 | assisted | User Agreement §4.D forbids the use of automated or AI tools to access, scan or scrape the service. The public API gives the PGN, not the Game Review text. To confirm: Game Review runs on an imported PGN. |
| 3 | ChessMind AI | 1 | assisted | Terms (§0.2): automated access forbidden AND "benchmarking" forbidden — legal review / permission before any collection (§4.1). |
| 4 | Lumichess | 1 | auto | Collected in development (§0.1: free per-move comment, no account). "Explain" needs an account (2 a week free). Clause for legal review (§4). |
| 5 | Chessalyz.ai | 1 | assisted | Terms forbid automated or scripted access. |
| 6 | Chess DNA | 1 | assisted | Site moved to chessdna.app; terms forbid scraping (§0.2). |
| 7 | Chessiro | 1 | assisted | Terms forbid collecting data without permission; account needed (§0.2). |
| 8 | ChessAgine | 1 | auto | Open source (AGPL); measured on a self-hosted instance of the published version, version recorded. |
| 9 | Duolingo Chess | 3 | assisted | Terms forbid data mining, robots and scraping. Only a game against a friend reaches the service: two accounts, two operators. |
| 10 | Chessvia | 1 | auto | Free account, PGN paste. The free offer gives a per-move label and one written "AI Overview" a day; per-move written explanations are on paid plans (§0.3). To confirm on the live service: the free overview is a written explanation of the moves of the drawn game. If it is not, the service is not measured in this edition (written explanations reserved for a paid plan), unless the pre-registration decides a plan (PROTOCOL §6.7). |
| 11 | Chessdock | 1 (game link) | auto | Collected in development (§0.1) by the Lichess game link (no PGN entry); some mistakes locked without an account. Clause for legal review (§4). |
| 12 | Chess Coach – AI Chess Tutor (app) | 1 | assisted | Assisted by caution: §7 of its terms forbids automated use of the backend. App-only: collected on an Android device or emulator. |
| 13 | IQChess | 3 | assisted | Terms: "No bots unless explicitly permitted". Play only, so two accounts, two operators. To confirm: the review covers the game as played. iqchess.com is a parked page; iOS app "IQChess Pro". |
| 14 | DecodeChess | 1 | auto | Clause for legal review (§4): outputs stated to belong to the service. |
| 15 | ScanChess | 1 | auto | Collected in development (§0.1) with a free account, signed in: the AI coach's three paragraphs at each turning point of the reviewed side, one explanation per game from the free allowance (two a week on the Free plan, five a day during the 7-day Pro trial of a new account; §0.1). |
| 16 | ChessBase (Tactical Analysis) | 1 | assisted | Desktop software sold under a paid licence, with no free offer: not measured in this edition (written explanations reserved for a paid plan), unless the pre-registration decides to buy the licence (PROTOCOL §6.7). Assisted until its terms are read. Natural-language comments at the moments the analysis selects (threats, mistakes, why a capture fails), with variations and symbols; not every move (§0.4). |
| 17 | ChessCompass | 1 | assisted | Free review, no account: the coach explains each of the reviewed player's moves in plain words and what was better (§0.4). Assisted until its terms are read (terms page not found). |
| 18 | CircleChess | 1 (scoresheet upload) | assisted | App; analysis states where the game went wrong, the stronger move and why (§0.4). To confirm at the first run: the "why" is written text, and the scoresheet reading reproduces the drawn game unchanged (PROTOCOL §3.2). Assisted until its terms are read. |
| 19 | Fritz 21 (Full analysis) | 1 | assisted | Desktop software sold under a paid licence, with no free offer: not measured in this edition (written explanations reserved for a paid plan), unless the pre-registration decides to buy the licence (PROTOCOL §6.7). Assisted until its terms are read. Natural-language commentary ("verbose" mode) at selected moves, with variations and symbols (§0.4). |
| 20 | Maia Chess | 1 | assisted | PGN paste or Lichess study link, guest account. Templated text per position on the candidate moves: outcome, findability for humans by rating, tempting blunders (§0.4). Assisted until its terms are read. |
| 21 | Sensei Chess | 4 | auto | Free account; the organiser's first BOT account is linked as Lichess username, and the game replayed on Lichess is listed and analysed (§0.1, §0.3). Collected: the coach's paragraphs at each critical position of the reviewed side. The free daily allowance is respected (PROTOCOL §6.7). |

Every service of this table is measured on its free offer (PROTOCOL §6.7). The pre-registration states the final list of an edition, with each service's class, route, mode, and the free offer used or the plan decided.

## 2. To confirm (2)

| Service | Point to settle on the live service | Likely route / mode if confirmed |
|---|---|---|
| Chessigma | The free per-move verdict is collected in development, guest session, no account (§0.3). The free verdict is what is measured. The detailed "Explain" text is paid: it is collected only if the pre-registration decides a plan for this service (PROTOCOL §6.7); the pre-registration states whether it does. | 1 / auto |
| Chessy (iOS, Elazar Stefansky) | Chat coach on the games of a linked Chess.com/Lichess account, no PGN import (§0.4). To settle: the service accepts a Lichess BOT account and reads the casual game replayed on Lichess (PROTOCOL §3.3, route 4), and what it writes is an explanation of the moves of that game. If the replayed game does not reach it, the service is not measurable on the drawn corpus (§3). | 4 / assisted (iOS app, terms not read) |

## 3. Looked at and excluded (128: 7 not measurable on the drawn corpus, 121 excluded)

The benchmark needs a written explanation, in text, of the moves of a game supplied by the user (imported PGN or game link, or a game replayed into the service), produced automatically. The services marked "Not measurable on the drawn corpus" cannot receive the drawn game (PROTOCOL §3.4): either they explain only games played against their own AI, or they read only the games of a linked Lichess account and do not accept the game replayed on Lichess between two BOT accounts (PROTOCOL §3.3, route 4). A service that reads only the games of a linked Lichess account and accepts the replayed game is measurable (§1). They are published in that class with the reason and receive no figures. The other services below lack the feature the benchmark needs and are out of scope (PROTOCOL §3.1).

| Service | What it offers | Missing feature |
|---|---|---|
| 365Chess | online game database and explorer | game database; no explanation of a supplied game |
| Aimchess | skill diagnosis on six axes from linked Chess.com/Lichess/Chess24 accounts, personalised lessons (§0.4) | aggregate report; no per-move written explanation of a supplied game |
| AmazingTalker (chess) | marketplace of private tutors | human coaching; no automated explanation |
| Analysis-chess.com | statistical report on a player's games | statistics only; no move-by-move explanation |
| Apprendre-les-echecs-24h.com | French video training, blog, club | courses; no explanation of a supplied game |
| Apprendrelesechecs.com | French text and video lessons | courses; no explanation of a supplied game |
| Arena Chess GUI | engine interface | engine or engine interface; no written explanation |
| BanksiaGUI | analysis and engine tournament interface | engine or engine interface; no written explanation |
| BetterChess | free review with one turning point in one line; spoken AI coach during games (§0.3) | no per-move written text of a supplied game; the coach is spoken |
| BlackBox Chess | recurring-mistake report from your own games (§0.3) | grouped report; moves listed with their cost, no written explanation |
| Blindfold Chess Trainer (Dawid Wrzesinski) | blindfold playing app | play only; no explanation of a supplied game |
| Blitzstream | French community club, monthly masterclass | courses; no explanation of a supplied game |
| Blitz Tactics | rapid puzzle trainer | puzzles only; text only on its own exercises |
| Capakaspa | French news and play portal | news and articles; no explanation of a supplied game |
| CheckmateX | spaced-repetition opening trainer | opening trainer; no explanation of a supplied game |
| Chess4Life | children's academy, weekly lessons | human teaching; no automated explanation |
| Chessable | interactive spaced-repetition courses | text only on its own courses |
| Chess Assistant / Aquarium 2026 (ChessOK) | desktop database and analysis software with automatic game analysis (§0.4) | annotates with move marks, evaluations, variations and reference games; no written explanation |
| ChessAtlas | opening repertoire trainer | opening trainer; no explanation of a supplied game |
| ChessBase Opening Encyclopaedia 2026 | opening encyclopaedia | reference content; no explanation of a supplied game |
| Chessbook | opening repertoire builder | opening trainer; no explanation of a supplied game |
| Chessbuddy | spaced-repetition tactics trainer | puzzles only; text only on its own exercises |
| Chess Coach Pro (KemigoGames) | offline themed puzzles | puzzles only; text only on its own exercises |
| Chess.com Coaches | directory of independent coaches | human coaching; no automated explanation |
| ChessDojo | training programme by rating cohort | courses; no explanation of a supplied game |
| Chessdriller | spaced repetition of openings from Lichess studies | opening trainer; no explanation of a supplied game |
| Chess Endgame Trainer (Propersh, iOS) | endgame positions to play out | puzzles only; text only on its own exercises |
| Chess Endgame Training (supertorpe) | open-source endgame trainer | puzzles only; text only on its own exercises |
| Chess Evaluation Training | position evaluation exercises | puzzles only; text only on its own exercises |
| Chessflare | written AI review of games synced from a linked Chess.com/Lichess account; the PGN import gives a board without text (§0.3, §0.4) | Not measurable on the drawn corpus: the synchronisation reads only the rated games of the linked Lichess account, and a replayed game is casual; rated games between two accounts of the same holder are not played (PROTOCOL §3.4) |
| ChessFox | online courses from one coach | courses; no explanation of a supplied game |
| Chessgames.com | historical game database | game database; no explanation of a supplied game |
| ChessGenius | mobile playing engine | engine or engine interface; no written explanation |
| ChessGoals | video and PGN courses, questionnaire audit | courses; no explanation of a supplied game |
| ChessGPT AI Chess Coach | LLM coach with Stockfish, iOS | Not measurable on the drawn corpus: explains only games played against its own AI, so the drawn game cannot reach it (PROTOCOL §3.4) |
| Chessify | cloud engine analysis | engine moves only; no written explanation |
| Chessimo | spaced-repetition tactics app | puzzles only; text only on its own exercises |
| Chess in Schools and Communities (UK) | charity, chess in schools | human teaching; no automated explanation |
| Chess Insights (Android, Trewa Tech) | statistics of Chess.com/Lichess games | statistics only; no move-by-move explanation |
| Chessity | step-by-step method for beginners and schools | courses; no explanation of a supplied game |
| Chessiverse | human-like bots, bot tournaments | Not measurable on the drawn corpus: explains only games played against its own AI, so the drawn game cannot reach it (PROTOCOL §3.4). Clause for legal review (§4) |
| ChessKid | play and lessons platform for children | play and lessons; no explanation of a supplied game |
| Chesskit | open-source Stockfish web analyser (§0.4) | per-move label and best move; no written explanation |
| ChessLecture.com | video lesson library | courses; no explanation of a supplied game |
| Chessline.io | AI-generated opening repertoire | opening trainer; no explanation of a supplied game |
| Chess Log (iOS) | game journal with a Lichess explorer | journal and explorer; no written explanation |
| Chessly | video courses, drills, move explanations inside its courses (§0.4) | text only on its own courses; no review of a supplied game |
| Chessmaster AI | mobile game against an AI, with commentary | Not measurable on the drawn corpus: explains only games played against its own AI, so the drawn game cannot reach it (PROTOCOL §3.4) |
| Chessmate (trychessmate.com) | mobile spaced-repetition opening trainer | opening trainer; no explanation of a supplied game |
| ChessMatec / ChessWorld | learning for children and schools | courses; no explanation of a supplied game |
| ChessMonitor + OpeningTree | statistics and explorer of your own games | statistics only; no move-by-move explanation |
| ChessMood | GM video courses and community | courses; no explanation of a supplied game |
| ChessMoveFinder | best-move calculator, Stockfish in the browser | engine moves only; no written explanation |
| Chess Position Trainer 5 | opening repertoire software | opening trainer; no explanation of a supplied game |
| ChessPuzzle.net | puzzle bank and structured academy | puzzles only; text only on its own exercises |
| Chessreps | spaced-repetition opening trainer | opening trainer; no explanation of a supplied game |
| Chess-Steps / Chess Tutor | step method, Windows software | courses; no explanation of a supplied game |
| Chess & Strategy | French editorial site and video coaching | articles and human coaching; no explanation of a supplied game |
| ChessTactics.org | online tactics manual | puzzles only; text only on its own exercises |
| ChessTempo | tactics and openings training | puzzles only; text only on its own exercises |
| Chess Tracker | Chess.com statistics dashboard | statistics only; no move-by-move explanation |
| Chess Universe | gamified mobile play | play only; no explanation of a supplied game |
| Chess University | video courses by rating level | courses; no explanation of a supplied game |
| Chessvision.ai | position scanner and e-book reader | position scanning; no explanation of a supplied game |
| Chess Vision Trainer | blindfold visualisation app | visualisation exercises; no explanation of a supplied game |
| Chess Wizards (US) | after-school classes for children | human teaching; no automated explanation |
| Chessworld.net | correspondence play and video lessons | play only; no explanation of a supplied game |
| ChessX | open-source PGN database | game database; no explanation of a supplied game |
| Club d'échecs en ligne Marc Quenehen | live online lessons | human teaching; no automated explanation |
| Creachess | French chess news | news and articles; no explanation of a supplied game |
| CT-ART / Chess King | interactive courses and CT-ART tactics | text only on its own puzzles and courses |
| Cute Chess | engine GUI and command line | engine or engine interface; no written explanation |
| Dan Heisman | one-to-one coach and author | human coaching; no automated explanation |
| DarkSquares | visualisation and blindfold training | visualisation exercises; no explanation of a supplied game |
| Diagonal Chess | independent coach and 30-day digital method | human coaching; no automated explanation |
| Disco Chess | woodpecker-method puzzles | puzzles only; text only on its own exercises |
| Dr. Wolf | beginner AI coaching app | Not measurable on the drawn corpus: explains only games played against its own AI, so the drawn game cannot reach it (PROTOCOL §3.4) |
| École Apprendre les Échecs | French online chess school | courses; no explanation of a supplied game |
| En Croissant | open-source desktop analysis interface | engine or engine interface; no written explanation |
| Europe Échecs | French chess media with a play zone | news and articles; no explanation of a supplied game |
| Everyman Chess | chess book publisher | books and publications; no explanation of a supplied game |
| FICS | free play server | play only; no explanation of a supplied game |
| Forward Chess | interactive chess book reader | books and publications; no explanation of a supplied game |
| HIARCS Chess Explorer Pro | desktop analysis and database software (§0.4) | post-game analysis writes symbols, evaluations and variations; no written explanation |
| ICC (Internet Chess Club) | play server with puzzles | play only; no explanation of a supplied game |
| iChessU / Chess Coach Online | online coaching school | human coaching; no automated explanation |
| IdeaChess | tactics and mate puzzles | puzzles only; text only on its own exercises |
| Improve my Chess | GM video coaching programme | courses; no explanation of a supplied game |
| KCF Academy (Kasparov Chess Foundation) | live group lessons taught by GMs | human teaching; no automated explanation |
| Killer Chess Training | daily live GM lessons | human teaching; no automated explanation |
| Komodo Dragon | commercial chess engine | engine or engine interface; no written explanation |
| LearningChess.net | interactive courses by level | courses; no explanation of a supplied game |
| Leela Chess Zero | open-source neural network engine | engine or engine interface; no written explanation |
| Lichess | free server with computer analysis of imported games (§0.4) | per-move label and best move ("Inaccuracy. Bd7 was best."); no written explanation |
| Lichess Coaches | directory of titled coaches | human coaching; no automated explanation |
| Listudy | open-source spaced-repetition trainer | opening trainer; no explanation of a supplied game |
| Lucas Chess | open-source desktop training interface | training and engine analysis; no written explanation |
| Lumbra's Gigabase | downloadable game database | game database; no explanation of a supplied game |
| Magnus Trainer | playful lessons app | courses; no explanation of a supplied game |
| MyChessPlan | diagnosis and 30-day plan from a Chess.com username (§0.3) | grouped report, not per move; no import of a supplied game |
| New in Chess | chess magazine and book publisher | books and publications; no explanation of a supplied game |
| NextChessMove | best-move calculator | engine moves only; no written explanation |
| Nibbler | open-source Leela/Stockfish interface | engine or engine interface; no written explanation |
| Noctie.ai | human-like AI opponent, move grades, flashcards (§0.4) | one fixed phrase per grade; no explanation of why |
| Old School Chess | AI coach and lessons for adult beginners | Not measurable on the drawn corpus: explains only games played against its own AI, so the drawn game cannot reach it (PROTOCOL §3.4) |
| Opening Scanner | opening repertoire scanner | opening trainer; no explanation of a supplied game |
| Opponent Insights (Chrome extension) | opponent statistics extension | statistics only; no move-by-move explanation |
| Outschool (chess) | marketplace of live classes for children | human teaching; no automated explanation |
| Playchess | ChessBase play server | play only; no explanation of a supplied game |
| Play Magnus | app to play Magnus at every age | play only; no explanation of a supplied game |
| Preply (chess) | marketplace of tutors over video | human coaching; no automated explanation |
| qchess.net | drills toolkit and over-the-board database | drills and database; no explanation of a supplied game |
| Really Bad Chess | chess game with random pieces | play only; no explanation of a supplied game |
| Remote Chess Academy | GM video courses | courses; no explanation of a supplied game |
| Saint Louis Chess Club | club with online lessons and videos | human teaching; no automated explanation |
| Scid vs PC | chess database software | game database; no explanation of a supplied game |
| Shredder Chess | engine software with post-game analysis (§0.4) | a better line where the move was not optimal; no written explanation |
| SocialChess | correspondence chess app | play only; no explanation of a supplied game |
| SparkChess | play against bots and multiplayer | play only; no explanation of a supplied game |
| Stockfish | open-source chess engine | engine or engine interface; no written explanation |
| Superprof (chess) | directory of private teachers | human coaching; no automated explanation |
| Take Take Take | review of games synchronised from a Lichess account; account required (§0.1, §0.2) | Not measurable on the drawn corpus: the service reads only the games of a connected Lichess account and refuses a Lichess BOT account, the only kind allowed to replay a game move by move (PROTOCOL §3.4) |
| Tornelo | tournament management | tournament tool; no explanation of a supplied game |
| Udemy (chess) | video course marketplace | courses; no explanation of a supplied game |
| WintrChess | free game analyser (§0.4) | move classifications only; no written explanation |
| World Chess | FIDE play platform with masterclasses | play only; no explanation of a supplied game |
| WTHarvey | archive of mate puzzles | puzzles only; text only on its own exercises |
| Wyzant (chess) | tutor marketplace | human coaching; no automated explanation |

## 4. Clauses for legal review before publication

Publishing raw texts and captures (PROTOCOL §14.1) is quotation for the purpose of review. The following clauses are submitted to legal review before the pre-registration:

| Service | Clause (paraphrase, to re-read on the live page) |
|---|---|
| DecodeChess | Outputs of the service are stated to belong to the service. |
| Chessdock | Reuse of the service's content requires permission (terms §6; page and access date in §0.2). |
| ChessMind AI | "Use the Services … for competitive intelligence, benchmarking…" is a prohibited activity (§0.2). |
| Chessiro | "Scrape or collect data from the platform without permission" (§0.2). |
| Lumichess | Figures stated to be "not comparable". |
| Chessiverse | Clause flagged in the review of the terms; its wording is quoted at the re-reading before the edition (§5). |

### 4.1 Decisions on these clauses and on free accounts

1. **ChessMind AI and Chessiro are not collected, not even by hand, without a written permission from the service or a favourable legal opinion.** Without one, they are listed as "not measured: terms forbid benchmarking / collection without permission". A request for permission is made in writing; its wording and its recipient are approved before it is sent.
2. **AI texts behind a free account are in scope** (Lumichess "Explain", ScanChess AI coach, and the same for any service that presents such a text as its analysis of the game): a free account is open to any user, so the text behind it is part of what the service gives for free. The operator creates the free accounts; collectors reuse a persistent browser profile in which the operator has signed in, and never type a password. Each such route is recorded as "free account" in the pre-registration (PROTOCOL §6.7).

## 5. Re-check before each edition

For every service: re-read the terms (automated access, scraping, reuse of outputs, multiple accounts); confirm the route actually works on the live service with a test game that is not part of any corpus; confirm what the free offer gives (written explanations of a supplied game, usage limits, account required or not) and, where written explanations are reserved for a paid plan, that plan and its price; record URLs and access dates. Changes in class, route or mode are listed in the pre-registration with their reason.
