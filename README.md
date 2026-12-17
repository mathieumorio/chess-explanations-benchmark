# Chess explanations benchmark

A measurement of how reliable the written explanations of chess game-review services are: each checkable statement a service writes about a move is extracted, judged on the board with a public engine at published settings, and published with a certificate that anyone can re-check by hand.

**Who runs it.** The benchmark is designed and run by Mathieu Morio, publisher of [ChessPivot](https://www.chesspivot.com), which is one of the measured services. The organiser conducts the whole measurement himself. What a reader can rely on is therefore what is published here and with the results: the method fixed before any collection, the draw on a public randomness beacon, every claim with its verdict and certificate, and contests open to everyone after publication, each published in full with its outcome.

## Edition 2026-12

| Step | Date |
|---|---|
| Pre-registration frozen and published here | 2026-12-17 |
| Draw of 32 games (drand round announced in the pre-registration) | 2026-12-17 |
| Collection window | 35 days from the draw |
| Planned publication of the results | 2027-01-26 |

Files of the pre-registration, in [`edition-2026-12/`](edition-2026-12/):

| File | Content |
|---|---|
| `PREREGISTRATION.md` | the filled form: services, offers used, corpus, engine, extraction, calendar, costs |
| `PROTOCOL.en.md`, `PROTOCOL.fr.md` | the protocol (the English text prevails) |
| `DEFINITIONS.md` | how each kind of claim is judged |
| `SERVICES.md` | which services are in scope, and why the others are not measured |
| `preregistration-edition-2026-12.zip` | the archive of the five files above |
| `preregistration-edition-2026-12.zip.ots` | OpenTimestamps proof of the archive |
| `SHA256SUMS.txt` | SHA-256 of the archive and of each file |

To check the date of the archive: `ots verify preregistration-edition-2026-12.zip.ots` ([opentimestamps.org](https://opentimestamps.org)).

The code of the tool is not published: a public verifier would be a free filter that any service could plug in to remove its own errors before display. The hash of the version that runs is in the pre-registration, and every verdict can be re-checked without the tool, from its certificate.

## Contact

Comments on the pre-registration, and, after publication, contests of a verdict, complaints about a rule and reports of a collection defect: contact@chesspivot.com.
