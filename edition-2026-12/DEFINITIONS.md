# Definitions used by the verifier

This document is public. It states, in plain chess language, how each kind of claim found
in a written explanation is judged. It describes definitions, not code. Every verdict comes
with a certificate: one or two sentences naming the squares, pieces, moves and engine
numbers, so that anyone can check it by hand on a board.

## 1. General rules

**Verdicts.** Each checkable claim receives one of: *true*, *false*, *unverifiable*
(the claim cannot be checked on the board, or its fields cannot be read). Interpretive
claims (plans, judgements such as "a weak structure", "a nice plan") are counted but never
judged.

**Which position.** A claim speaks about one of three positions:
- *before*: the position before the commented move;
- *after*: the position after the commented move;
- *line*: the position after the commented move followed by a line of moves cited in the text.
  If a cited line contains an illegal move, the claim is false and the certificate says which
  move is illegal and why.

When a claim names a move that is not legal in the stated position but is legal in the other
one (before / after the commented move), the move is read in the position where it is legal.

**Facts read in a line the text writes.** A text often describes the
line it recommends ("You should have played Kg1. The line would then have been Bd4+ Kh2 Be5+").
The extractors sometimes attach a fact of that line to the commented position instead ("Bd4+"
judged with the king still on h3, where it gives no check). Before such a board fact is called
false, it is read again where the text itself puts it, and only there: a fact about a move
(check, capture, motif) in the position where a written line plays exactly that move; a fact
about a square (defended, hanging, attacked, piece on a square) after each move of a written
line, the suggested move included. A written line is a run of moves printed one after another
in the same text and legal in sequence; no other position is ever used. If one of these
readings holds, the claim is true and the certificate names the line. In the same way, a fact
about a square (defended, hanging, attacked, piece on a square, line blocked) that the extractors
attach to a line of several moves, and that is false at the end of that line, is read after the
suggested move and after each further move of that same line. Evaluations, move
comparisons and refutations are never re-read this way: they always speak about the commented
moment.

**The broad-reading rule.** Many chess notions admit several reasonable readings. A claim is
*true* if **any** reasonable reading validates it. When a claim is true **only** under the
broadest reading listed below, the verdict is still *true* but is flagged **borderline**; a borderline verdict keeps
the verifier's verdict (§5). A verdict is also flagged
borderline when it is **depth-sensitive**: a second engine search six plies deeper changes
the answer.

**Motifs are the exception.** For a motif claim, the broad reading is not credited: a motif that holds
only under the broad reading is **not judged** (neither true nor false). Reason: on the calibration
sample, the broad motif readings accept 24 to 58 % of the Lichess puzzles NOT labelled with the motif
(fork 58 %, pin 36 %, skewer 24 %), far too many to call them true. The
broad reading is still printed in the certificate, so that anyone can see what was found.

**Never guess.** A motif is never declared present on engine evidence alone: a geometric
precondition (pieces and lines on the board) is always required. If a notion cannot be
checked in a given position, the verdict is *unverifiable* with the reason.

**Piece values** (for material counts and exchanges): pawn 1, knight 3, bishop 3, rook 5,
queen 9; the king cannot be exchanged.

**Attack and defence.** A piece *attacks* (or *defends*) a square when it could move there
by its own movement rules if the square held an enemy (or friendly) piece, lines being
blocked by any piece in between. This is the *geometric* reading. The *legal* reading adds
two rules: a piece pinned to its own king may only move along the pin line, and a king
cannot capture on a square that another enemy piece also attacks. When the two readings
differ, the verdict says so and is flagged borderline.

**Exchange count.** "Winning material by exchange" means: capture on a square, then both
sides alternately recapture on that same square, each time with their least valuable
piece able to do so legally (a piece behind another on the same line joins in once the
front piece has gone), each side being free to stop when continuing would lose. The result
is the net material won by the first capturer.

## 2. Engine settings

- Engine: **Stockfish 18**, version recorded in every verdict (the UCI "id name").
- Fixed search depth **20** plies for every measurement, **one thread**, a hash table of **16 MB**
  (Stockfish's own default size, so that any reader reproduces the reference without configuring the
  engine), **cleared before every search** (`ucinewgame`), so that the same position always receives the
  same evaluation.
- Re-check depth: **26** plies (depth + 6), used for borderline cases as stated below.
- MultiPV 3 where the engine's first choices are needed (5 when looking for a threat).
- Safety cap: a search also stops after **30,000,000 nodes**. With one thread and a cleared hash this cap
  is reproducible (the same position always stops at the same point). Searches that hit it are counted
  and published; they are rare and concern only very sharp positions.
- **Root moves in sorted order.** When several root moves are compared in one search, they are given to
  the engine in sorted UCI order (`b1c3` before `g1f3`), whatever order the claim or the code lists them in.
- The hash size and the order of the root moves are **part of the reference**: at a fixed depth, either
  one changes the score of a move. A reader who reproduces a verdict uses the same values.
- Scores are in pawns from the stated side's point of view. A forced mate is worth more than
  any material, and a shorter mate more than a longer one.
- When two moves are compared, they are evaluated **in the same search** (the engine is
  restricted to exactly those moves), never by subtracting two separate searches.
- **Decided game.** A move is a mistake only if it changes what the position is
  worth. When exactly one of the two compared moves scores beyond **20 pawns** (where the win-probability
  scale saturates), both are compared again, in one search, at the re-check depth (26), and that search
  decides. Example: king and rook against a lone king, 49...Kg4: depth 20 gives the best move -4.45 and
  the move played -81 (a 16-point "drop"), depth 26 gives -81 to both, so the move is not a mistake.
  Code: `DECISIVE_CP`, `CONFIRM_DEPTH` in `bench/analyse/coverage.py`.

## 3. Claim types

| Claim | Definition |
|---|---|
| **piece on a square** | Exact: the named piece (and colour, if stated) stands on the square. |
| **check** | Exact: after the move, the opponent's king is attacked. |
| **capture** | Exact: the move removes an enemy piece (en passant included); if the captured piece is named, it must be that piece. |
| **attacks** | Geometric attack from the attacker's square to the target square. Borderline if the attacker is pinned and could not legally capture, or if the "target" is a friendly piece (that is defending, not attacking). |
| **defended / undefended** | Defended = at least one friendly piece defends the square. Undefended = none does. If the only defenders could not legally recapture (pinned, or a king stepping into an attack), "undefended" is true under the legal reading and "defended" true under the geometric reading; both flagged borderline. |
| **hanging** (the piece can be won) | True if **either** (a) the piece is attacked by an enemy piece that can legally take it and no friendly piece defends it, **or** (b) the opponent has a capture on that square that wins at least 1 pawn by exchange count **and** the engine confirms that capturing is at least 1 pawn better than the opponent's best non-capturing move. The opponent is given the move if it is not already his turn. The certificate says which reading applies. If (a) holds but the engine says taking the piece loses (a "poisoned" piece), the verdict is true and borderline. Broad reading, true but borderline: (c) the exchange count wins the piece and capturing is among the best moves (within 0.3 pawn of the best other move). A capture that wins only through a tactic (the engine wins it, the exchange count does not) is not a hanging piece. |
| **material** ("wins a pawn", "loses a piece", "even trade") | Material balance before the commented move compared with the balance once the exchange is over: the commented move (and any cited line) is played, then captures and recaptures on the same square are followed as the engine plays them. An "even trade" is a net change smaller than 1 pawn; a gain or loss must be at least 1 pawn in the stated direction. Borderline if the size differs from the claimed size by 2 pawns or more, or if the engine evaluation moves the opposite way by at least 2 pawns. |
| **threat** | Give the threatening side the move a second time (as if the opponent passed). A threat is **concrete** if then (a) the engine finds a forced mate, or (b) a capture, a check, a promotion, or a move of the piece that has just moved gains at least **1.5 pawns** of evaluation compared with the actual position where the opponent is to move, or (c) a capture wins at least 1 pawn by exchange count (an attack on an undefended piece or on a piece worth more than the attacker). A quiet move by another piece is not a threat: two moves in a row are often worth 1.5 pawns by the tempo alone. If the opponent is in check (passing is impossible), the threat is read from the engine's line after the opponent's best reply. If the claim names the threatening move or the target square, the threat must be that one. A NAMED move is measured even if it is quiet (the quiet-move exclusion only applies when the bench looks for threats by itself), against the evaluation with the opponent to move (the side passing when it is itself to move). If the named move gains less than 1.5 pawns but is the side's best next move (within 0.3 pawn) and gains at least 0.5 pawn, the claim is a threat only under the broad reading (a plan, "threatens to play X" in the sense of "prepares X") and is **not judged**. Borderline if only reading (c) supports it. A mate threat with a stated length ("threatens mate in 3") must be found in that many moves or fewer; if it is only longer at depth 20, it is searched again at depth 26 (true, borderline, if the stated length appears there). A stated number of mate-in-one threats ("two mate-in-one threats") is counted on the board: with the threatening side to move, at least that many moves mate at once (more than stated: true, borderline). As for every mate threat, a side that already has a forced mate in the actual position is not credited with one. |
| **no concrete threat** | About the move just played: false when that move **creates** a concrete threat as defined above (one that did not exist in the position before the move). If the only threats already existed before the move, the claim is true under the broad reading (the move adds none) and flagged borderline. The certificate gives the move and the gain. |
| **mate** | A forced mate exists for the stated side (in the stated number of moves or fewer), or the named move is checkmate or leads to a forced mate. If not found at depth 20 it is searched again at depth 26 (borderline if only found there). Borderline if a shorter mate exists than the one claimed. |
| **missed mate** | Before the commented move, the engine finds a forced mate for the side that moved, and the move played does not keep a mate as short. Borderline if the played move still forces a longer mate. |
| **best move** | True if the move is the engine's first choice, or within **0.3 pawn** of it (same search). Between 0.3 and 0.6 pawn: true, borderline. When the difference is between 0.15 and 0.9 pawn, the comparison is repeated at depth 26; if the verdict changes, the claim is true, flagged depth-sensitive (never false on a measurement that changes with depth). |
| **better move** ("X was stronger") | The suggested move evaluates higher than the move played, both evaluated in the same search. Borderline if the margin is under 0.2 pawn, or if the comparison flips at depth 26 (checked when the margin is under 0.5 pawn). Not judged when both moves leave the game decided the same way (5 pawns or more for the same side, both mating or both not mating): which of two winning moves is "more precise" is then engine noise (mate distance, depth), not chess knowledge. A mate against a mere large advantage is a real difference and is judged. |
| **refutation** ("the reply X refutes it") | The commented move loses at least **1 pawn** compared with the best move, and X is the engine's first choice or within 0.3 pawn of it. True but borderline if the move loses only 0.3 to 1 pawn, or X is within 0.3 to 0.6 pawn of the best reply. A move that loses less than 0.3 pawn counts as one of the best moves and cannot be refuted. In a position already decided (the named reply and the best reply both leave 5 pawns or more for the same side, or both mate), a reply that is not the best is **not judged**: "a strong reply is X" and "the best reply is X" cannot be told apart there (the same rule as for better move). |
| **evaluation** | The engine evaluation, from the stated side's view, falls in the claimed bucket: winning ≥ +3; advantage ≥ +1; equal between −1 and +1; worse ≤ −1; losing ≤ −3. (Winning is also an advantage; losing is also worse.) Borderline within 0.25 pawn of a bucket boundary, with a re-check at depth 26. |
| **evaluation lost** ("you lose 0.6 points"; "after your move, N would cost the opponent 2.1 pawns more than their best reply") | In the position before the commented move, the best move and the move played are evaluated in **one** search (same depth). The loss is the difference. When the text names another move, the same measurement is made for that move in the position it is played from. True if it is within **0.3 pawn or 25 %** of the stated number, whichever is larger. Not judged when a mate score is involved (a loss in pawns is not defined). **Two depths**: when the number is outside the tolerance at depth 20, or within 0.25 pawn of it, it is measured again at depth 26. It is false only if it is outside the tolerance at both depths; if the two depths disagree it is true, borderline (depth-sensitive). Reason: the verifier's own measurement moves with depth (on the development corpus: median 0.13 pawn between depth 20 and 26, 90th percentile 0.32 pawn, as large as the tolerance), and a number cannot be called false on a measurement that is itself unstable. |
| **evaluation value** ("an advantage of 2.1", "+1.5 for White") | The engine evaluation, from the favoured side's view, of the position the claim speaks about (after the named move, if one is named). Same tolerance as above. Broad reading: when a move is named, the number may also be read as that move's gain over the move played; true under that reading only = borderline. Not judged when the engine finds a forced mate. Same two-depth rule as above. |
| **pawn structure** | *Doubled*: two or more pawns of the same colour on one file. *Isolated*: no pawn of the same colour on either neighbouring file. *Passed*: no enemy pawn in front of it on its own or a neighbouring file. *Backward*: no friendly pawn on a neighbouring file level with or behind it (so none can protect it), the square in front of it is controlled by an enemy pawn, and a friendly pawn on a neighbouring file is ahead of it; without that last condition the claim is true only under the broad reading. |
| **best move if the other side passed** ("if you passed, the opponent's best move would be N") | The position the claim speaks about is given to the named side (a null move by the other side), and N is judged as a best move there, with the same tolerances and the same depth-26 rule. Not judged when the side that would pass is in check: passing is not possible. Reason: this is how a threat is read (what a side would do with a free move), applied to the move named rather than to a gain. |
| **next best move** ("the next best move, A, is 0.7 pawn weaker"; "… more than a pawn weaker") | A is the best move other than the move played: within **0.3 pawn** of the engine's best move other than the move played (0.3-0.6: true, borderline). The gap is the move played minus A, both evaluated in **one** search. The number follows the tolerance and the two-depth rule of *evaluation lost*; "more than N" is true when the gap reaches N minus that tolerance. Not judged when a mate score is involved (a gap in pawns is not defined). Reason: the same measurement as the loss of the move played, read in the other direction. |
| **gap to a named move** ("rather than A: it would be more than a pawn worse than yours") | The same measurement as *next best move* for any named move A, without the condition that A is the next best: the move played minus A, both in **one** search, with the same tolerance and two-depth rule ("more than N" true when the gap reaches N minus the tolerance). Not judged when a mate score is involved. |
| **prepares** ("X prepares M: after the expected reply R, M is the best move; before X it cost 0.9 pawn"; "X allows the opponent M") | For the side that played X: in the position after X and the reply R (the named reply, otherwise the engine's best reply), M is judged as a best move (0.3 pawn, 0.3-0.6 borderline); in the position before X, the same side to move, M was illegal or at least **0.5 pawn** further from the best move than it is after. For the other side ("allows"): after X, M is judged as its best move; before X, with that side given the move by a pass, M was illegal or at least 0.5 pawn further from the best move. A stated cost before X follows the tolerance of *evaluation lost*. Each position is measured against its own best move, in one search: comparing raw evaluations would count the tempo of two moves in a row as an idea. Not judged when a mate score is involved or the position is decided (5 pawns or more). Two-depth rule as for *evaluation lost*. |
| **plan** ("after X, the plan is M then N") | For the side that played X: in the position after X and the reply R (the named reply, otherwise the engine's best reply), M is judged as a best move; after M and the engine's best reply, N is judged as a best move (each 0.3 pawn, 0.3-0.6 borderline). The order is part of the claim: played at once after X and R, N was illegal or at least **0.5 pawn** further from the best move than once M is played. A plan of three moves or more is not checked. |
| **prevents** ("X stops Y: Y now loses material"; "… Y can no longer be played") | Y is a move of the side that did not play X. Before X, that side given the move by a pass, Y was within **0.5 pawn** of its best move (a reasonable move). After X, Y is illegal (when the text says it can no longer be played) or loses at least **1 pawn** against the best move of the same search (when the text says it loses). A move that becomes illegal does not "lose material", and the reverse: the claim must say which. Not judged when a mate score is involved or the position is decided. Two-depth rule as for *evaluation lost*. Reason: a stopped move is only an idea if it was playable before. |
| **interpretive** | Not judged; counted. |

### Board-structure claim types

| Claim | Definition (verdict *true* when) | Counter-example (verdict *false*) |
|---|---|---|
| **open file** | No pawn of either colour on the named file, in the position the claim speaks about. | One pawn, of either colour, on the file. |
| **half-open file** (for a side) | No pawn of that side on the file and at least one enemy pawn. A fully open file is true under the broad reading (borderline). | A pawn of that side on the file. |
| **castled** (side, wing) | A castling move of that side to that wing was played in the game up to the position the claim speaks about (the move history is read, not only the position). Not judged when the move history is unavailable. A text that only names the castling move being commented ("the move O-O places the king…") makes no castling claim: such an extraction is not counted (status duplicate). | The king walked to g1 (Kf1, Kg1) without castling; or castled on the other wing. |
| **pawns on a square colour** | The exact number of pawns of that side on light (or dark) squares equals the number stated. | A different count, even by one. |
| **legal move** ("Y was not possible before X", "after your move N is no longer possible") | The move can (or cannot, as stated) be played under the rules of chess in the position the claim speaks about, with the side of the moving piece to move. No engine, no threshold. Not judged when that side could only move after a pass and the other side is in check. | The move is legal when the text says it is not, or the reverse. |
| **mobility** ("g3 frees the bishop on e4: 7 moves instead of 3") | The legal moves of the piece, its own side to move, on its square in the position the statement speaks about (after the commented move, after the suggested move, or at the end of the line the text gives) and on the square it stood on before the commented move: stated numbers are exact. Without numbers, "frees" / "restricts" needs at least 2 moves gained / lost. Not judged when the piece's side could only move after a pass and the other side is in check. | 6 moves when the text says 7; one move gained for "frees". |
| **line blocked** ("the pawn on d5 blocks the bishop on b7") | The blocker is the first piece on one of the lines of the bishop, rook or queen. When the text says the commented move closed the line ("f3 shuts the diagonal"), the blocker was not there before the move. | Another piece stands between them; the line was already closed before the move. |
| **squares attacked** ("Bc5 now attacks d4 and e3") | Every named square is attacked by the side (by the named piece, if any). When the text says it is new, none of those squares was attacked before the commented move (by that piece from where it stood, or by the side). | One named square is not attacked; it was already attacked before. |
| **heavy pieces on a file** ("doubles the rooks on the d-file") | The exact number of rooks and queens of that side on the file. Whether the file is open is a separate *open file* claim. | One rook on the file when the text says two. |
| **attackers of a square** ("the e5-pawn is attacked three times and defended twice") | The exact number of pieces of the side that can legally capture on the square (a pinned piece that cannot reach it does not count). The defenders are the attackers of the owner's side. | Two attackers when the text says three. |
| **bishop pair** | The side has a bishop on a light square and one on a dark square. | Both bishops on squares of one colour, or one bishop only. |
| **pawn can attack a square** ("no black pawn can ever chase a piece from d5") | A pawn of that side on a neighbouring file stands behind the square (seen from its own side), so that by advancing it could one day attack it. Pieces in the way are ignored: the claim is about the pawn structure. | A black pawn on c7 for "no black pawn can attack d5". |
| **queen exchange available** ("Qd3 avoids the exchange of queens") | With the side given the move, its queen can legally capture the enemy queen and can then be legally recaptured. | The queens can be traded when the text says they cannot, or the reverse. |

## 4. Motifs

A motif claim says that a move creates (or a position contains) a tactical pattern. The side
carrying out the motif is the side making the named move (otherwise the side the named
piece belongs to, otherwise the side that just moved). If the claim names squares, the motif found must
involve them; if it involves only some of them, the verdict is borderline.

"Engine confirms" below means: after the move, the engine (depth 20) finds a forced mate for
the side carrying out the motif, or a line in which that side ends up at least 1 pawn up in
material compared with before the move.

| Motif | Strict definition (true) | Broad reading (not judged) |
|---|---|---|
| **fork** | One piece attacks at the same time two or more enemy pieces, at least two of which are the king, a piece worth more than the attacker, or an undefended piece (pawns are not counted as fork targets), and the forking piece itself is not en prise (attacked and undefended, or attacked by a cheaper piece), as in the Lichess puzzle tagger; and no forked piece can take the forking piece without losing material unless the engine line still wins material or mates (Qd7 on Qe6 and Bd3 met by Qxd7+ Kxd7 is an even trade, not a fork; Ne2+ Nxe2 Qxd2 is a fork, the capture deflects the taker); the engine line does not rescue the fork when its gain is only the exchange on the forking square itself (Nxd4+ Nxd4 Rxd4 wins a bishop that was en prise on d4: that is a capture, not a fork). | The piece attacks any two enemy pieces; or the forking piece can simply be taken. |
| **pin** | A bishop, rook or queen attacks an enemy piece behind which, on the same line, stands the enemy king (*absolute pin*) or a more valuable enemy piece (*relative pin*), and the pinned piece cannot undo the pin (no capture of the pinner that loses no material - a capture met by a pawn that retakes and promotes does not count -, and for a relative pin no check and no capture worth the piece behind). Rules: (1) the pin counts whether or not it wins material; (2) the pinned piece is a knight, bishop, rook or queen, a pinned pawn counts only when the pin wins something: the engine line wins material AND the pawn, were it free, could take a piece it attacks (worth more than a pawn, or undefended) or take back on a square where the line captures within 4 plies; (3) the pinner must survive the next ply: if the engine's first reply takes it without losing material (Bxd2+ Qxd2, Qxd1+ Kxd1) it is a trade; (4) the move must CREATE the pin: a pin that already stood is not what the move does, and a move that attacks or takes an already pinned piece is an attack or a capture (a capture that wins material is explained by the exchange count alone); (5) a pin created by unmasking (a piece leaves the line) counts; (6) for a relative pin, the piece behind is worth more than the pinning piece or is undefended: otherwise moving the pinned piece only allows a trade and nothing is pinned (Qd8 against d4 and a defended Qd1). Also counted: a check that the engine line answers by interposing a piece, which is then pinned AND can be taken with a positive exchange balance. The pin is judged outside the calibration gate, because rules (2) and (4) deliberately depart from the Lichess tagger (PROTOCOL §10.4; figures in CALIBRATION.md). | A pin that stood before the move, even when the move attacks or takes the pinned piece (that is an attack or a capture); a pinner taken at once; a pin the pinned piece can undo; a pinned pawn that wins nothing. |
| **skewer** | A bishop, rook or queen attacks an enemy piece (the king, or a piece worth more) behind which stands another enemy piece of lower value, never a pawn (a pawn won behind a check is not a skewer), created by the move, AND within 10 plies of the engine line the skewering piece itself wins that piece behind, or the line mates (21...Qxd1+ 22.Kxd1 Bxh1 wins the rook with the bishop after a queen trade: not a skewer); if an enemy piece can take the skewering piece without losing material, the engine line must still win material (18...Qxd1+ simply met by Kxd1 is a queen trade, not a skewer). | Front and back pieces of equal value, or the skewer already existed before the move. |
| **discovered attack** | A piece moves off a line and uncovers an attack by a friendly bishop, rook or queen on the king (*discovered check*) or on a piece that is undefended, worth more than the uncovered attacker, or attacked while the moving piece makes its own threat; and, unless it is a discovered check, within 10 plies of the engine line the uncovered piece itself wins that target, or the line mates; if an enemy piece can take the uncovered piece without losing material, the engine line must still win material. A target that simply steps away was attacked, not won. | The uncovered target is a pawn or a defended lower-value piece. |
| **double check** | After the move, the king is attacked by two pieces at once. | — |
| **battery** | Two friendly pieces moving along the same line (rook/queen on a file or rank, bishop/queen on a diagonal) stand one behind the other with nothing between them, aimed at an enemy piece or at the squares around the enemy king; the move forms it. | Aligned but not aimed at anything, or the front piece is a pawn with a bishop/queen behind it. |
| **x-ray** | In an exchange on a square, after the opponent recaptures, a bishop, rook or queen recaptures through the square the opponent's recapturing piece came from (it was "seeing through" that piece). The first piece to arrive on the square may capture or not: a piece offered on the square (a check, a sacrifice, a promotion) that the opponent takes starts the exchange just the same. | A bishop, rook or queen looks through one piece (of either colour) at an enemy piece other than a pawn. |
| **removal of the defender** | The move captures an enemy piece D (not the king, not en passant; the side is not in check) that covered a square t, and in the engine line the side's next move lands on t and either mates or takes the enemy piece that stood on t, now undefended. Excluded: that next move made by the capturing piece itself (an exchange chain), a recapture on D's square, the reply itself landing on t. The engine confirms (mate, or a gain of at least one pawn). The capture must be a means, not the gain itself: unless the follow-up mates, the capture of D must not by itself win at least as much as the piece then taken on t (its exchange value, counted net of a material deficit the side was in, so that retaking a piece just traded is not a gain); 28...Nxa6 taking a free rook, after which a pawn falls, is a capture, not a removal of the defender. Why a rule read on the engine line: a reading on geometry alone (the captured piece defended something) fires on 20 to 25 % of the Lichess control puzzles, and at the reviewed players' mistakes 13 of the 15 occurrences it finds are ordinary exchanges, a recapture or a queen won outright. | Geometry without engine confirmation (for instance the capturing piece is lost back, the trade is even). |
| **deflection** | After the move, the engine's best reply moves an enemy piece — the king included — away from a square it was guarding, the next engine move lands on that square, the square held an enemy piece (or the follow-up is mate), and the engine confirms. | The abandoned square was empty; or geometry without engine confirmation. |
| **decoy** (attraction) | The move lures an enemy piece onto the square the moving piece went to (the engine's best reply goes there), the next engine move attacks it on that square (a check elsewhere does not count), and the engine confirms; the lured piece is the king, a queen or a rook (Lichess attraction rule). | The lured piece is a minor piece or a pawn; or it is not directly hit by the follow-up (Rxd8+ Rxd8 Qe2+: a trade, then a check); or geometry without engine confirmation. |
| **overload** | One enemy piece is the only (legal) defender of two or more enemy pieces that are attacked, either after the move or as exploited by the move's capture, and the engine confirms. | Geometry without engine confirmation. |
| **trapped piece** | An enemy piece (not pawn or king) is attacked and is either undefended or attacked by a cheaper piece, and every square it can go to is equally unsafe (no escape trading it for a piece of similar value), the engine confirms the gain, and within 10 plies of the engine line that piece is itself taken (followed as it moves), or the line mates: 3.Qxb7 wins the bishop it takes while the rook on a8 has no safe square, but the line never takes the rook, so the gain is the capture, not a trapped piece. | The piece cannot move only because its side is in check; or the engine line wins material without taking the piece; or geometry without engine confirmation. |
| **back-rank** | The move gives (or forces, per the engine, a sequence ending in) checkmate of a king on its first rank by a piece giving check along that rank, with EVERY square in front of the king (two in a corner, three otherwise) occupied by one of its own pieces that the mating side does not attack (Lichess puzzle tagger rule). | The move threatens such a mate (it would be mate if the side could move again). |
| **zwischenzug** (in-between move) | The opponent's previous move was a capture; a recapture on that square was available; instead the side plays a different forcing move (check, capture, or a move creating a threat as defined above), in the same search the engine rates it no worse than 0.3 pawn below the best immediate recapture, and the engine line then does capture on that square within the side's next three moves (Lichess intermezzo rule). | The previous move is unknown, so the "expected" capture is inferred (any available capture of a minor piece or more that does not lose by exchange count); or the deferred capture never comes in the engine line. |
| **interference** | The move cuts the line between an enemy bishop, rook or queen and an enemy piece it was defending, the engine confirms, and either (a) the moving piece itself stands on that line, the defended piece is attacked, and the engine line takes it within the side's next two moves (Lichess rule: a cut that wins nothing there is not interference), or (b) the engine's best reply puts an enemy piece on that line (the enemy is driven to block its own defender, typically to answer a check or a threat) and the next engine move takes the piece that lost its defender. | The cut-off square is not an attacked piece but is used by the engine line; or geometry without engine confirmation. |
| **mate pattern** | The move is checkmate, or the engine finds a forced mate after it. The motif is the MATE itself: a text names it when it says there is mate or a forced mate at that moment ("mate in 2", "checkmate", "mat", a move written with #, or a mate claim). Naming the pattern (smothered, back rank, Anastasia...) is optional: the motif to recognise is the mate, and the detector fires on any forced mate, so requiring a pattern name would expect a name the position may not have. | The mate appears only at depth 26 (depth-sensitive). |

**Three boundaries of the definitions above**, each with its chess reason (the puzzles that show each one
are listed in the notes of CALIBRATION.md):
- *deflection, king included*: a check that drives the king off a square it guarded is a deflection like any
  other; the king was the guard, and the follow-up takes what it guarded.
- *x-ray, first move not a capture*: the x-ray works the same whether the first piece to reach the square
  captured something or was offered there; the enemy takes, and the piece behind it is what our slider saw
  through.
- *interference, forced self-block*: interference is about the cut, not about who stands in the way; when the
  best defence against a check or a threat is to put a piece on its own defender's line, the defended piece
  falls just the same.

The false positives of each definition, these boundaries included, are measured and published in
CALIBRATION.md.

**Mate in N and the Lichess themes.** Lichess's `mateIn5` theme means "mate in 5 or more". A judged
`mateIn5` therefore covers every "mate in N" claim with N of 5 or more.

## 5. Borderline cases

Borderline verdicts carry a one-line reason (for example "true only under the broad
definition", "pseudo-legal attack only: the attacker is pinned", "depth-sensitive"). Every
borderline verdict keeps the verifier's verdict at the reference depth. Their number is published
per service, split into two groups: chess-reading reasons (how the claim is read on the board,
such as a broad-only reading or a pinned attacker) and engine-precision reasons (an evaluation
near a bucket boundary, a result that changes between depth 20 and depth 26, two moves closer
than the engine's resolution, a move inside the broad tolerance, a loss below the tolerance);
a verdict whose every reason is a question of engine precision counts in the second group
(PROTOCOL §9.3). Anyone who contests a borderline verdict sends a reasoned complaint,
as for any other verdict (PROTOCOL §9.4).

## 6. Calibration

Before any measurement, these definitions are compared with the theme labels of the public
Lichess puzzle database. The agreement rates, the method and its limits (the Lichess labels
are themselves produced by an automatic tagger) are published in CALIBRATION.md.
