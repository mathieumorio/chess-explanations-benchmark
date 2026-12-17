# Banc d'essai de la fiabilité des explications — Protocole

Version française, destinée aux lecteurs francophones. La version de référence est l'anglaise (`PROTOCOL.en.md`) : le contenu est le même, et en cas d'écart c'est le texte anglais qui fait foi.

- Version du protocole : 1.0.0
- Documents associés : `DECISIONS.md` (décisions figées), `DEFINITIONS.md` (définition de chaque type d'affirmation et de chaque motif), `SERVICES.md` (périmètre des services), `PREREGISTRATION_TEMPLATE.md` (formulaire rempli avant chaque édition).
- Lecteurs : les opérateurs, les éditeurs des services mesurés et le public. Aucune connaissance en programmation n'est nécessaire.

« DOIT », « NE DOIT PAS » et « PEUT » ont ici leur sens normatif habituel.

---

## 1. Objet, et ce qui n'est pas mesuré

1.1. Le banc d'essai mesure, de façon reproductible, la fiabilité des **explications écrites** que les services d'analyse de parties et de « coach IA » donnent pour les coups d'une partie, ainsi que le nombre de motifs tactiques que chaque service nomme correctement.

1.2. Une explication écrite, c'est le texte qu'un service affiche à son utilisateur à propos d'un coup (« ce coup perd le cavalier e5 », « les Blancs font une fourchette roi-tour »). Chaque texte est découpé en petites affirmations factuelles, les **affirmations** (§7). Toute affirmation vérifiable sur l'échiquier est contrôlée sur la position et au moteur (§8).

1.3. Le banc d'essai est conçu, exécuté et publié par un seul organisateur, qui exploite l'un des services mesurés ; ce service est mesuré exactement selon les mêmes règles que tous les autres. La confiance dans les résultats repose sur trois garde-fous (§2.4) : la preuve publiée, qui permet de recontrôler chaque verdict à la main ; les contestations ouvertes à tous après la publication, avec des corrections publiques et datées ; les cas limites comptés à part. Ce que ces garde-fous ne couvrent pas est dit au §15.1.

1.4. Le banc d'essai **ne mesure pas** :

- la force de jeu d'un moteur, ni la justesse des évaluations chiffrées ou des étiquettes de coup (« Gaffe », « Imprécision ») affichées sans texte — les étiquettes sont relevées, mais pas notées dans cette version du protocole ;
- la qualité pédagogique, le ton, la clarté, la lisibilité, l'ergonomie, la rapidité, le prix ou le rapport qualité-prix ;
- les affirmations d'interprétation (plans, jugements stratégiques du type « structure de pions faible »), qu'aucun échiquier ne permet de trancher : elles sont comptées et leur part est publiée, mais elles ne sont pas jugées ;
- les explications attachées aux exercices, cours ou problèmes propres à un service, ni l'entraînement par un humain ;
- la stabilité des textes d'un service d'une demande à l'autre ;
- un service dans son ensemble : seulement le texte qu'il a produit sur les parties tirées au sort, pendant la fenêtre de collecte, par la voie d'entrée consignée.

1.5. Le banc d'essai ne produit ni note globale ni classement unique. Il publie, pour chaque service, un ensemble de chiffres accompagnés de leur incertitude (§12).

## 2. Rôles et garde-fous

2.1. **Organisateur.** Il conçoit le protocole, fournit et exécute l'outil (code, documentation, configuration) et conduit toute la mesure : tirage, collecte, extraction, vérification, statistiques (§9.2). Il paie les coûts directs de la mesure : la consommation d'API des modèles d'extraction (§7.2) et les formules que le préenregistrement décide éventuellement d'acheter (§6.7) ; chaque montant est publié avec les résultats (§14.1). Il publie les résultats (§14.5). L'organisateur exploite l'un des services mesurés ; ce service est mesuré exactement selon les mêmes règles que tous les autres. Ce fait est écrit en tête de toute publication des résultats, avec la manière de vérifier chaque chiffre (§14.4). Le nom de l'organisateur et celui de son service sont des champs du préenregistrement.

2.2. **Opérateurs.** Personnes agissant pour l'organisateur, qui mènent la collecte assistée (§6.3) et détiennent les comptes : un compte par service et par personne, ouvert par elle-même (§6.7). Quand une voie d'entrée exige deux comptes ouverts sur le service mesuré (§3.3, voie 3), ils appartiennent à deux personnes différentes. Les deux comptes BOT Lichess de la voie 4 (§3.3) sont détenus par l'organisateur. Les opérateurs signent la déclaration de confidentialité (annexe A) avant toute remise d'un élément confidentiel.

2.3. **Éditeurs.** Ce sont les éditeurs des services mesurés. Rien ne leur est envoyé avant la publication ; le jour de la publication, chaque éditeur reçoit son dossier (§13.1). À partir de la publication, ils peuvent, à tout moment et comme tout lecteur, contester un verdict, réclamer contre une règle ou signaler un défaut de collecte (§13.2) ; ils peuvent commenter à tout moment le préenregistrement publié (§5.2). Ils n'ont pas d'autre rôle.

2.4. **Ce sur quoi repose la confiance.** Trois garde-fous :

1. **La preuve publiée.** Chaque texte recueilli, chaque affirmation, la position, le verdict et son certificat sont téléchargeables ; un certificat se lit et se recontrôle à la main, sur un échiquier et avec le moteur public aux réglages publiés (§8.1, §8.6). Le tirage est reproductible à partir d'une balise publique (§4). Le préenregistrement est daté et publié avec son empreinte avant toute collecte (§5.1). Le journal est chaîné (§6.9), et l'empreinte du code exécuté est publiée (§9.1).
2. **Les contestations ouvertes à tous après la publication, avec des corrections publiques et datées.** À partir de la publication, tout éditeur et tout lecteur peuvent contester tout verdict, à tout moment ; chaque contestation est examinée et publiée intégralement avec sa suite (§9.4, §9.5, §13.2). Une contestation qui modifie un verdict conduit à corriger publiquement les chiffres publiés : un registre des corrections daté sur la page des résultats, et les fichiers de données corrigés publiés à côté des fichiers d'origine, qui restent téléchargeables (§13.3).
3. **Les cas limites comptés à part.** Ils gardent le verdict du vérificateur, et leur nombre est publié pour chaque service, réparti en raisons de lecture échiquéenne et raisons de précision du moteur (§9.3).

2.5. **Verdicts individuels.** Un verdict n'est modifié que si une contestation montre que son certificat est faux (§9.4), ou par une règle corrigée appliquée à tous les services (§9.6). Les cas limites gardent le verdict du vérificateur (§9.3), et l'erreur du vérificateur est établie par le matériel de validation de la méthode (§9.7).

## 3. Périmètre des services et voies d'entrée

3.1. **Dans le périmètre** : un service qui rédige une explication des coups d'une *partie*, que celle-ci soit importée d'ailleurs ou jouée sur le service. **Hors périmètre** : un service dont le texte n'existe que sur ses propres problèmes, cours ou exercices ; l'entraînement par un humain.

3.2. La partie tirée au sort DOIT parvenir au service **intacte** : mêmes coups, même ordre, depuis la position initiale standard.

3.3. La **voie d'entrée** de chaque service suit un ordre fixé à l'avance ; on retient la première que le service accepte :

1. **Import** : collage du PGN, envoi d'un fichier PGN ou adresse de la partie.
2. **Mode deux joueurs sur un même appareil** : l'outil rejoue la partie coup par coup dans ce mode.
3. **Deux comptes** : deux comptes ouverts sur le service lui-même, détenus par deux opérateurs différents, y rejouent la partie en partie amicale non classée, puis demandent l'analyse. Cette voie n'est employée que si les conditions d'utilisation du service l'autorisent.
4. **Rejeu sur Lichess** : pour un service sans import, qui ne lit que les parties d'un pseudonyme Lichess relié au compte de l'utilisateur. La partie tirée est rejouée coup pour coup sur Lichess entre deux comptes BOT détenus par l'organisateur, par l'API Bot officielle de Lichess, seule manière qu'admet Lichess de jouer des coups par programme. Le rejeu est une partie amicale (non classée) sur défi direct, à la cadence de la partie tirée ; le joueur analysé garde sa couleur ; une partie qui ne s'est pas terminée sur l'échiquier se termine comme le dit son résultat (le perdant abandonne, ou la nulle est conclue d'un commun accord). Les deux comptes BOT indiquent sur leur profil Lichess à quoi ils servent. Le premier compte BOT est relié au service comme pseudonyme Lichess, et l'analyse est demandée sur la partie rejouée. Chaque rejeu est consigné au journal avec son identifiant Lichess.

3.4. Un service que la partie tirée ne peut atteindre par aucune de ces voies est classé **« non mesurable sur le corpus tiré »**, publié avec son motif, et ne reçoit aucun chiffre. Deux cas : un service où l'on ne peut jouer que contre son propre robot ; et un service qui ne lit que les parties d'un compte Lichess relié et n'accepte pas la partie rejouée par la voie 4 (il ne lit que les parties classées, ou il refuse un compte BOT, par exemple), le motif publié étant le refus constaté. Un service de ce genre qui accepte la partie rejouée est mesurable.

3.5. Le classement des services (mesurables, à confirmer, non mesurables, exclus), avec la voie d'entrée et le mode de collecte de chacun, figure dans `SERVICES.md`, qui liste tous les services examinés, y compris les services examinés puis exclus, chacun avec son motif. Il découle d'une revue des conditions d'utilisation et des pages publiques de chaque service (les pages lues et leurs dates de consultation sont consignées dans `SERVICES.md`) et se revérifie sur les pages en ligne avant chaque préenregistrement. La liste qui vaut pour une édition est celle de son préenregistrement.

## 4. Le tirage au sort

4.1. **Source.** Les parties sont tirées de la base publique de Lichess (database.lichess.org), pour un mois civil fixé dans le préenregistrement. Ce mois DOIT déjà être publié au moment du préenregistrement, afin d'en citer le fichier et la somme de contrôle. Chaque édition tire un nouveau corpus ; aucune partie ne sert deux fois.

4.2. **Graine.** La graine est la valeur aléatoire d'un tour de la balise publique d'aléa drand (League of Entropy), sur la chaîne nommée dans le préenregistrement (par défaut la chaîne principale « quicknet »). Le tour retenu est **le premier tour drand émis à l'heure UTC annoncée dans le préenregistrement, ou juste après** ; son numéro se calcule à partir de l'origine (`genesis_time`) et de la période (`period`) publiées de la chaîne, et figure dans le préenregistrement. Personne, organisateur compris, ne peut connaître ni influencer cette valeur à l'avance. Chacun peut la récupérer ensuite. L'outil vérifie que l'aléa publié est bien l'empreinte SHA-256 de la signature du tour, et vérifie cette signature BLS avec la clé publique de la chaîne inscrite dans l'outil (jamais une clé renvoyée par le serveur), au tirage puis de nouveau à partir du journal avant la suite du run ; le résultat est consigné au journal. Chacun peut refaire ce contrôle, avec l'outil ou avec le client de référence de drand.

4.3. **Éligibilité.** Une partie est éligible si, dans la base : la variante est Standard ; la partie est classée ; elle part de la position initiale ; elle s'est terminée « Normal » ou « Time forfeit » ; elle compte de 20 à 80 coups complets inclus (numéro du dernier coup = arrondi supérieur de demi-coups / 2, soit 39 à 160 demi-coups) ; les deux joueurs ont un classement ; elle entre dans l'une des strates ci-dessous. Une partie plus courte donne trop peu d'explications ; une plus longue rend la collecte démesurée.

4.4. **Strates.** Huit strates, croisant quatre tranches de classement et deux cadences :

| Tranche (classement des deux joueurs) | Blitz | Rapide |
|---|---|---|
| 800–1199 | 800-1199/blitz | 800-1199/rapid |
| 1200–1599 | 1200-1599/blitz | 1200-1599/rapid |
| 1600–1999 | 1600-1999/blitz | 1600-1999/rapid |
| 2000–2399 | 2000-2399/blitz | 2000-2399/rapid |

La cadence est la catégorie Lichess de la partie, calculée comme le fait Lichess à partir de la cadence de jeu : durée estimée = temps de base en secondes + 40 × incrément en secondes ; ultrabullet sous 29 s, bullet sous 179 s, blitz sous 479 s, rapide sous 1 499 s, partie lente au-delà. Les classements sont ceux de Lichess, tels qu'enregistrés dans la base (ce ne sont pas des ELO FIDE). Une partie dont les deux joueurs relèvent de tranches différentes n'est pas éligible : le niveau de chaque strate reste ainsi sans ambiguïté.

4.5. **Règle de sélection.** Pour chaque partie éligible, l'outil calcule
`selection_hash = sha256(seed_bytes ‖ game_id)`,
où `seed_bytes` désigne les 32 octets de l'aléa de la balise et `game_id` l'identifiant Lichess de 8 caractères, codé en ASCII. Dans chaque strate, on retient les *n* parties dont l'empreinte est la plus petite parmi **toutes** les parties éligibles du mois. Le résultat ne dépend pas de l'ordre de lecture de la base : n'importe qui peut refaire le tirage à partir du seul fichier du mois et de la valeur de la balise. Une exécution d'édition DOIT parcourir le fichier du mois en entier. (L'outil permet, en développement, de s'arrêter après un certain volume de données ; une telle exécution favorise les parties du début du mois et ne sert jamais pour une édition.)

4.6. **Camp analysé.** Le camp dont les coups sont notés est lui aussi tiré : l'outil calcule `sha256(seed_bytes ‖ game_id ‖ "side")` ; si son premier octet est pair, ce sont les Blancs, sinon les Noirs. Quand le service laisse choisir, on lui demande d'analyser ce camp ; les explications données sur les coups de l'autre camp sont recueillies et publiées, mais non notées.

4.7. **Effectifs.** Le minimum est de 20 parties par édition. Réparti également sur huit strates, cela donne **3 parties par strate, soit 24 parties** : c'est la valeur par défaut, que le préenregistrement PEUT relever (5 par strate, soit 40 parties, sont recommandées si le budget le permet). Le raisonnement :

- le camp analysé d'une partie de 20 à 80 coups joue de 20 à 40 coups ; compte tenu de la densité observée d'affirmations vérifiables, un service produit de l'ordre de **20 affirmations jugées par partie**, soit environ 500 par service sur 24 parties ;
- les affirmations d'une même partie ne sont pas indépendantes (mêmes types de position, même manière d'écrire). Les intervalles se calculent donc en rééchantillonnant les **parties**, pas les affirmations (§12.3). Avec un effet de grappe de 2 à 3, l'échantillon effectif tombe à 170–250 affirmations, ce qui donne un intervalle à 95 % d'environ ±6 points autour d'une précision de 80 % : de quoi distinguer un service juste 9 fois sur 10 d'un service juste 7 fois sur 10, pas de départager deux services à quelques points l'un de l'autre ;
- les strates garantissent que chaque niveau et les deux cadences sont représentés. Elles ne sont pas conçues pour conclure strate par strate, et aucun chiffre par strate n'est mis en avant.

4.8. **Moments.** Chaque demi-coup de chaque partie tirée est un *moment*, repéré par la partie et le numéro de demi-coup (1 = premier coup des Blancs), avec la position avant et après le coup.

## 5. Préenregistrement et calendrier

5.1. Avant toute collecte de l'édition, l'organisateur remplit `PREREGISTRATION_TEMPLATE.md` et fige une archive qui réunit :

- le formulaire rempli (organisateur et son service parmi les services mesurés, édition, chaîne et tour de la balise, heure annoncée, mois de la base et somme de contrôle du fichier, strates et effectifs, liste figée des services avec voie, mode et offre gratuite employée ou formule décidée (§6.7), nom, version et réglages du moteur, fournisseurs et modèles des extracteurs, fenêtre de collecte, date de publication prévue, coûts directs prévus, coordonnées des rôles) ;
- le présent protocole dans les deux langues, `DEFINITIONS.md` et `SERVICES.md` dans les versions qui seront appliquées ;
- l'empreinte de la version de l'outil qui sera exécutée (§9.1) et celle des consignes d'extraction.

L'organisateur calcule l'empreinte SHA-256 de cette archive et publie l'archive et son empreinte, datées, avant toute collecte de l'édition.

5.2. **Calendrier** (jours calendaires ; J = tour de la balise) :

| Quand | Quoi |
|---|---|
| avant J | Préenregistrement figé et publié avec son empreinte (§5.1) |
| J | Tour de la balise annoncé dans le préenregistrement ; tirage ; étalonnage du vérificateur figé (§10) |
| de J + 1 à J + 35 | Fenêtre de collecte (une collecte par service, §6.5, étalée sur autant de jours que l'exigent les limites d'usage des offres gratuites, §6.7) |
| après la collecte | Extraction, vérification, statistiques, grille d'évaluation, décompte des cas limites (§9.3) |
| jour de la publication | Publication (§14) ; chaque éditeur reçoit son dossier le même jour (§13.1) |
| à partir de la publication | Les contestations, les réclamations portant sur une règle et les signalements de défaut de collecte sont examinés à mesure qu'ils arrivent ; chaque correction est publiée avec sa date (§9.4 à §9.6, §13.2, §13.3) |

Les éditeurs peuvent commenter à tout moment le préenregistrement publié ; chaque commentaire et sa réponse sont publiés.

5.3. Rien ne change dans le préenregistrement après sa date de gel, qui précède le tour de la balise. Un formulaire modifié avant cette date est publié de nouveau avec une nouvelle empreinte, et la modification est inscrite dans le formulaire. Un changement devenu nécessaire après la date de gel (un service qui ferme, par exemple) est consigné comme **écart**, avec sa date et son motif, dans la section du rapport consacrée aux écarts.

## 6. Collecte

6.1. **Modes.** La collecte est **automatisée** (navigateur piloté ; émulateur Android pour les services uniquement mobiles), sauf si les conditions d'utilisation du service interdisent **expressément** l'accès automatisé. Le service est alors collecté en mode **assisté**. Le mode de chaque service est fixé dans le préenregistrement. Les quatre modes consignés sont `auto`, `assisted`, `replay_local` (voie 2) et `replay_two_accounts` (voie 3). Un service atteint par la voie 4 est collecté en mode `auto`, avec `replay_two_accounts` consigné comme voie.

6.2. **Mode automatisé.** L'outil fait entrer la partie par la voie retenue, demande l'analyse, parcourt les coups et enregistre ce qui s'affiche.

6.3. **Mode assisté.** L'outil prépare tout (fichier de la partie, compte, page). L'opérateur n'accomplit que deux gestes : ouvrir l'analyse et appuyer sur la commande « coup suivant » du service. L'outil enregistre ce qui s'affiche. La séance est filmée (enregistrement d'écran) ; le film est conservé par l'organisateur.

6.4. **Ce qui est enregistré.** Pour chaque coup : le texte visible à l'écran, lu dans la structure de la page ou l'arbre d'accessibilité, sans réécriture (seuls les espaces sont normalisés), rattaché au demi-coup auquel il se rapporte ; l'étiquette du coup si elle est affichée ; une capture d'écran ; l'heure ; le mode ; la langue de l'interface. L'interface est réglée en anglais partout où c'est possible, sinon dans la langue par défaut du service, consignée.

6.5. **Une collecte.** Chaque service est collecté une fois par édition, avec une analyse demandée à neuf pour chaque partie (un nouvel import quand la voie le permet). Les chiffres de l'édition sont calculés sur cette collecte (§12).

6.6. **Captcha.** Tout captcha, ou toute autre épreuve destinée à distinguer un humain d'un accès automatisé, arrête net la collecte automatisée du service ; celui-ci passe en mode assisté pour le reste de l'édition, et l'événement est consigné au journal. Aucun captcha n'est jamais résolu par un logiciel.

6.7. **Comptes et offre gratuite.** Chaque service est mesuré sur ce qu'il donne **gratuitement**. Quand un service exige un compte pour donner ses explications écrites, un compte gratuit est employé : un compte par service et par personne, ouvert par l'opérateur lui-même ; l'opérateur se connecte lui-même, et l'outil ne saisit jamais d'identifiant. Les limites d'usage de l'offre gratuite (parties par jour, par exemple) sont respectées telles quelles : la collecte s'étale sur autant de jours qu'elles l'exigent dans la fenêtre de collecte, et une partie que ces limites laissent non collectée à la fermeture de la fenêtre est consignée et publiée comme un échec (§6.8). On garde un rythme humain : aucune séance parallèle sur un même service, des pauses comparables à celles d'un utilisateur. Au sein d'une édition, tous les services collectés automatiquement reçoivent les mêmes bornes de pause, et les bornes employées sont consignées au journal pour chaque partie. Un service qui ne donne d'explication écrite de la partie tirée que sur une formule payante est classé **« non mesuré dans cette édition : explications écrites réservées à une formule payante »**, publié avec ce motif, et ne reçoit aucun chiffre. Le préenregistrement PEUT décider, service par service, d'acheter une formule : elle est alors déclarée (service, formule, prix, date), achetée par l'opérateur comme le ferait n'importe quel client et payée par l'organisateur (§2.1), et le service est publié avec la mention de la formule. Aucune autre formule payante n'est achetée. Aucun éditeur n'est prévenu à l'avance des comptes employés.

6.8. **Échecs.** Si un service échoue sur une partie (import refusé, analyse jamais produite, texte absent), l'outil réessaie une fois plus tard dans la fenêtre. Un échec persistant est consigné partie par partie et publié ; les chiffres du service portent alors sur les parties effectivement analysées, et le nombre de parties figure à côté de chaque chiffre.

6.9. **Journal.** Chaque étape (récupération de la balise, tirage, chaque événement de collecte, extraction, vérification, statistiques, rapport) est inscrite dans un journal. Chaque événement contient l'empreinte du précédent : toute modification, insertion ou suppression ultérieure rompt la chaîne. L'empreinte du dernier événement est publiée. Aucune donnée personnelle n'entre dans le journal (les comptes y sont désignés par des identifiants pseudonymes). Les captures sont publiées avec les données personnelles masquées ; l'organisateur conserve l'empreinte de chaque original non masqué.

## 7. Extraction des affirmations

7.1. Chaque texte recueilli est découpé en **affirmations atomiques** : de courts énoncés portant chacun sur un seul fait, dans une structure fixe (type d'affirmation, position visée, pièces, cases ou coups concernés). Les types sont listés au §8.2.

7.2. Le découpage est confié à **deux grands modèles de langage de deux fournisseurs différents**, nommés avec leur version exacte dans le préenregistrement, avec des consignes fixes (dont l'empreinte est préenregistrée), à température 0 quand le fournisseur l'autorise (certains modèles refusent tout réglage d'échantillonnage : leur première réponse est alors figée dans le cache d'extraction de l'édition, publié avec son empreinte, si bien que le découpage se rejoue à l'identique). Les modèles reçoivent le texte et la position, jamais le nom du service.

7.3. Une affirmation n'est **retenue** que si :

- les deux extracteurs la produisent (même type, même position, mêmes pièces, cases et coups ; quand tous deux citent le même coup recommandé, l'un comme le meilleur coup, l'autre comme un coup meilleur, la lecture la plus faible, que les deux soutiennent, est retenue comme coup meilleur), **et**
- chaque pièce, case et coup qu'elle cite existe dans la position concernée (une pièce citée sur une case doit s'y trouver ; un coup doit être légal).

7.4. Une affirmation que produit un seul extracteur (l'autre n'a produit aucune affirmation de même type et de même contenu identifiant) est un **désaccord**. Une affirmation que produisent les deux extracteurs mais qui ne peut être ancrée sur l'échiquier (pièce, case ou coup absent de la position concernée, citation qui n'est pas un extrait du texte, champ manquant ou illisible, type d'affirmation inconnu) est **inexploitable** ; un texte rattaché à un coup absent du corpus donne aussi un enregistrement inexploitable. Les affirmations inexploitables sont publiées avec leur motif. La part d'inexploitables et la part de désaccords sont deux chiffres publiés distincts (§12.2). Aucun arbitrage humain n'intervient dans l'extraction.

7.5. L'extraction ne corrige jamais un texte : un texte qui place une pièce sur la mauvaise case donne une affirmation inexploitable, pas une affirmation rectifiée. C'est une limite assumée (§15) : une erreur grossière sur l'échiquier peut finir « inexploitable » plutôt que « fausse ». La part d'inexploitables est publiée justement pour que cet effet reste visible.

7.6. **Un fait, une affirmation.** Quand un texte énonce deux fois le même fait vérifiable pour le même coup (même type, même position, mêmes pièces, cases, coups et nombres), la répétition est marquée **doublon** et n'est comptée nulle part : un service n'est ni pénalisé ni récompensé parce qu'il se répète. Les doublons sont publiés avec l'affirmation qu'ils répètent. Les affirmations interprétatives ne sont pas dédoublonnées (elles ne sont jamais jugées).

7.7. **Taux d'erreur de l'extraction, mesuré et publié.** Avant chaque édition, l'extraction (avec ses consignes et ses deux modèles préenregistrés) est mesurée de deux façons, publiées dans `EXTRACTION_VALIDATION.md` :

- **erreurs injectées** : des textes dont toutes les affirmations vérifiables ont été jugées vraies reçoivent chacun **une** erreur connue (chiffre hors tolérance, case changée, pièce changée, meilleur coup remplacé par un coup plus faible d'au moins 1 pion, « sans menace » sur un coup qui menace, motif inventé), tirée de façon déterministe avec une graine publiée ; ils passent par la chaîne complète (extraction puis vérification). Est publiée, par type d'erreur, la part qui finit en verdict « faux », avec son intervalle de confiance, et l'endroit où la chaîne perd les autres (non extraite, désaccord des extracteurs, inexploitable, jugée vraie, non jugée). Contre-épreuve : les mêmes textes non modifiés, extraits à nouveau, ne doivent produire aucun « faux » ;
- **échantillon annoté** : une trentaine de textes tirés au sort avec une graine publiée sont découpés à la main avant toute lecture de la sortie des extracteurs ; sont publiés le rappel et la précision de l'extraction, affirmation par affirmation, et la liste des écarts.

7.8. Les consignes d'extraction portent un identifiant de version unique, inscrit au préenregistrement ; l'identifiant de ces consignes est `extract-v1.7-2026-12-07`. Toute modification des consignes crée un nouvel identifiant (son empreinte change), et les deux mesures du §7.7 sont faites avec la version qu'applique l'édition.

## 8. Vérification

8.1. **Principe.** Seules les affirmations vérifiables sur l'échiquier sont jugées. Chacune reçoit un verdict — **vraie**, **fausse** ou **invérifiable** — et un **certificat** : une ou deux phrases en anglais courant, que chacun peut contrôler à la main sur un échiquier. Les affirmations d'interprétation ne sont pas jugées ; leur part est publiée.

8.2. **Types d'affirmation.** La définition exacte de chaque type et de chaque motif se trouve dans `DEFINITIONS.md`, qui fait partie du préenregistrement. En résumé :

| Type | Exemple de texte | Contrôlé par |
|---|---|---|
| `piece_at` | « le fou en c4 » | l'échiquier |
| `attacks` | « le cavalier attaque f7 » | l'échiquier |
| `defended` | « le pion e5 n'est pas défendu » | l'échiquier |
| `hanging` | « la tour a1 est en prise » | échiquier + moteur |
| `material` | « gagne un pion », « échange égal », « la fourchette ne gagne rien » (compté à partir du coup que nomme le texte) | échiquier + variante du moteur |
| `threat` | « menace de mat en h7 » | échiquier + moteur |
| `no_threat` | « il n'y a pas de menace concrète » | moteur |
| `check` | « Fb5+ est un échec » | l'échiquier |
| `capture` | « prend le cavalier » | l'échiquier |
| `mate` | « mat en 2 » | moteur |
| `missed_mate` | « tu as manqué un mat » | moteur |
| `best_move` | « le meilleur coup était Cd5 » | moteur |
| `better_move` | « De2 était plus fort » | moteur |
| `refutation` | « …Fxh2+ réfute le coup » | moteur |
| `eval` | « les Blancs gagnent » | moteur |
| `motif` | « une fourchette », « un clouage », « une enfilade »… | échiquier + moteur |
| `pawn_structure` | « pions doublés sur la colonne c » | l'échiquier |
| `legal_move` | « …c5 n'était pas jouable avant …Ca5 » | l'échiquier |
| `null_move_best` | « si tu passais ton tour, le meilleur coup adverse serait b4 » | moteur |
| `next_best_gap` | « le meilleur coup suivant, …Fe6, vaut 0,7 pion de moins » | moteur |
| `move_gap` | « plutôt que Ta2 : ce coup vaudrait plus d'un pion de moins que le tien » | moteur |
| `prepares` | « a4 prépare Cc4 : après …Fd7 c'est le meilleur coup ; avant a4 il coûtait 0,9 pion » | moteur |
| `plan` | « après a4, le plan est Cc4 puis Cb6 » | moteur |
| `prevents` | « Ff3 empêche …b5, qui perd désormais la tour a8 » | moteur |
| `mobility` | « g3 libère le fou e4 : 7 coups au lieu de 3 » | l'échiquier |
| `line_blocked` | « le pion d5 bloque le fou b7 » | l'échiquier |
| `square_control` | « Fc5 attaque désormais d4 et e3 » | l'échiquier |
| `file_heavy` | « Tfd1 double les tours sur la colonne d » | l'échiquier |
| `attackers` | « le pion e5 est attaqué trois fois » | l'échiquier |
| `bishop_pair` | « Fe2 garde la paire de fous » | l'échiquier |
| `pawn_can_attack` | « aucun pion noir ne pourra jamais chasser une pièce de d5 » | l'échiquier |
| `exchange_available` | « Dd3 évite l'échange des dames » | l'échiquier |
| `interpretive` | « un plan à long terme » | non jugé |

Les motifs sont : fourchette, clouage, enfilade, attaque à la découverte, échec double, batterie, élimination du défenseur, déviation, attraction, surcharge, pièce piégée, faiblesse de la dernière rangée, coup intermédiaire, rayons X, interception, schéma de mat.

8.3. **Verdicts.**

- **Vraie** : l'affirmation tient dans la position qu'elle vise, selon la définition.
- **Fausse** : l'échiquier, ou le moteur aux réglages fixés, la contredit.
- **Invérifiable** : on ne peut ni la confirmer ni la réfuter dans les limites fixées (par exemple l'absence d'un mat au-delà de l'horizon de calcul). Les invérifiables sont publiées et comptées, mais exclues du dénominateur de la précision.

8.4. **Définitions larges.** Les définitions sont volontairement larges : quand un motif admet plusieurs lectures raisonnables dans la littérature échiquéenne, l'affirmation est vraie si **une** lecture raisonnable la valide. On mesure si un énoncé se défend, pas s'il épouse le vocabulaire d'une école.

8.5. **Cas limites.** Un verdict est marqué *cas limite* quand :

- l'affirmation n'est vraie que selon la lecture large, pas selon la lecture stricte ; ou
- le verdict dépend de la profondeur : une seconde recherche du moteur, à la profondeur de contrôle préenregistrée, donne un verdict différent, ou une évaluation tombe dans la marge d'une frontière de catégorie définie dans `DEFINITIONS.md`.

Un cas limite garde le verdict du vérificateur à la profondeur de référence ; le nombre de cas limites est publié pour chaque service, réparti par raison (§9.3).

8.6. **Moteur.** Stockfish 18, dont la version, la profondeur, la profondeur de contrôle et les réglages sont fixés dans le préenregistrement : un seul fil d'exécution ; une table de hachage de 16 Mo, la taille par défaut de Stockfish, pour que tout lecteur reproduise la référence sans configurer le moteur ; la table vidée (`ucinewgame`) avant chaque recherche ; une profondeur de référence de 20 demi-coups, avec un plafond de 30 000 000 de nœuds par recherche ; une profondeur de contrôle de 26 demi-coups. Quand plusieurs coups sont comparés dans une même recherche, ils sont donnés au moteur dans l'ordre UCI trié. La taille de la table et l'ordre des coups font partie de la référence, car à profondeur fixe l'une comme l'autre change le score d'un coup. Avec ces réglages, une même position donne toujours le même résultat. Chaque verdict consigne le nom, la version, la profondeur du moteur et les évaluations employées. Les règles du jeu (légalité, attaques, échecs) sont calculées avec la bibliothèque libre python-chess. L'outil ne contient aucun code d'un service mesuré, celui de l'organisateur compris.

8.7. **Trois certificats commentés.** Les positions ci-dessous sont des illustrations, elles ne viennent d'aucun corpus. Les certificats sont rédigés en anglais, comme ceux qui seront publiés ; leur traduction suit.

*Exemple A — vraie (motif : fourchette).*
Position avant le coup : `r3k3/8/8/1N6/8/8/8/4K3 w - - 0 1`. Coup : 1.Cc7+. Texte : « Cc7+ fait une fourchette sur le roi et la tour. »
Affirmation : `motif` {name: fork, actor_square: c7, target_squares: [e8, a8], move_uci: b5c7}, position après le coup.
Verdict : **vraie**. Certificat : « After 1.Nc7+ the white knight on c7 gives check to the king on e8 and attacks the rook on a8. No black piece can capture on c7, so the king must move and White then plays Nxa8. » (Après 1.Cc7+, le cavalier blanc en c7 fait échec au roi en e8 et attaque la tour en a8. Aucune pièce noire ne peut prendre en c7 : le roi doit bouger, puis les Blancs jouent Cxa8.)

*Exemple B — fausse (défense).*
Position après 1.e4 e5 2.Cf3 Cc6 3.Fc4 Cf6 : `r1bqkb1r/pppp1ppp/2n2n2/4p3/2B1P3/5N2/PPPP1PPP/RNBQK2R w KQkq - 4 4`. Texte : « Le cavalier noir en f6 n'est pas défendu. »
Affirmation : `defended` {square: f6, value: false}, position après le coup.
Verdict : **fausse**. Certificat : « In this position the knight on f6 is defended twice: by the pawn on g7 and by the queen on d8, whose diagonal through e7 is open. » (Dans cette position, le cavalier f6 est défendu deux fois : par le pion g7 et par la dame d8, dont la diagonale passant par e7 est libre.)

*Exemple C — invérifiable (mat), schématique.*
Texte : « Les Blancs avaient un mat forcé ici. » Affirmation : `mate` {side: white, in_moves: null, move_uci: null}, position avant le coup.
À la profondeur de référence, le moteur donne un gros avantage aux Blancs mais aucun score de mat, et il en va de même à la profondeur de contrôle.
Verdict : **invérifiable**, marqué cas limite (dépend de la profondeur). Certificat : « At the fixed depth Stockfish finds no forced mate for White in this position, only a winning advantage; a mate longer than the search horizon cannot be excluded, so the claim is neither confirmed nor refuted. » (À la profondeur fixée, Stockfish ne trouve aucun mat forcé pour les Blancs, seulement un avantage décisif ; un mat plus long que l'horizon de calcul ne peut être exclu : l'affirmation n'est ni confirmée ni réfutée.) Si le texte avait dit « mat en 2 », l'affirmation aurait pu être contrôlée exhaustivement, et jugée vraie ou fausse.

## 9. Exécution, cas limites et contestations

9.1. **Le code.** L'outil est privé (§14.3). Avant toute collecte, l'organisateur fige la version qui sera exécutée : c'est elle qui fait foi pour l'édition, et l'empreinte de son archive est publiée au préenregistrement (§5.1). Le code de chaque édition a trois propriétés : chaque règle de l'extraction et de la vérification est justifiée par les définitions (`DEFINITIONS.md`) ; chaque règle s'applique de la même façon à tous les services (aucune règle, aucun seuil ni aucun chemin du code ne dépend du service qui a écrit le texte ; ce que chaque service affiche à l'écran est lu par `bench/collect/conventions.py`) ; l'outil ne contient aucun code d'un service mesuré, celui de l'organisateur compris. Le lecteur ne voit pas le code. Ce qu'il peut contrôler : chaque verdict, à la main, à partir de son certificat publié (§8.1) ; le tirage, refait à partir de la valeur de la balise et du fichier du mois (§4.5) ; la chaîne du journal (§6.9) ; et chaque contestation avec sa suite, publiée intégralement (§9.5).

9.2. **Exécution.** L'organisateur exécute toute la mesure par la commande unique `run-all`, qui collecte chaque service une fois (§6.5). Les seuls gestes manuels de la collecte sont ceux du mode assisté (§6.3). Le rapport de reproductibilité, publié avec les résultats (§14.1), donne les empreintes du binaire du moteur, du fichier d'étalonnage, des paquets figés et du code exécuté ; le tour de balise employé pour le tirage (§4.2) ; le résultat du contrôle d'intégrité du journal (§6.9) ; et chaque écart (§5.3).

9.3. **Cas limites.** Les cas limites (§8.5) gardent le verdict du vérificateur à la profondeur de référence. Leur nombre est publié pour chaque service, réparti en deux groupes de raisons :

- **raisons de lecture échiquéenne** : l'affirmation n'est vraie que selon la lecture large, ou toute autre raison qui tient à la façon de lire l'affirmation sur l'échiquier (par exemple une attaque seulement pseudo-légale, l'attaquant étant cloué) ;
- **raisons de précision du moteur** : une évaluation à moins de 0,25 pion d'une frontière de catégorie ; un résultat qui change entre la profondeur 20 et la profondeur 26 ; deux coups plus proches que la résolution du moteur ; un coup dans la tolérance large du meilleur coup ; un coup joué qui perd moins que la tolérance.

Un verdict compte en précision du moteur quand toutes ses raisons relèvent de la précision du moteur, en lecture échiquéenne sinon.

9.4. **Verdicts contestés.** À partir de la publication, sans limite de date, tout éditeur et tout lecteur peuvent contester un verdict individuel par une contestation motivée, qui désigne l'affirmation et argumente échiquier à l'appui (§13.2). L'organisateur examine chaque contestation, quel qu'en soit le nombre. Un verdict n'est modifié que si la contestation montre, sur l'échiquier ou par une ligne du moteur aux réglages de référence (§8.6), que le certificat est faux ; sinon, le verdict du vérificateur est maintenu. La décision et sa justification sont publiées (§9.5). Les **verdicts en vigueur** sont les verdicts du vérificateur auxquels s'appliquent ces modifications : à la publication, ce sont les verdicts du vérificateur (`verdicts.jsonl`) ; dès qu'une contestation a modifié un verdict, ils forment `verdicts_final.jsonl`. Un verdict modifié remplace le verdict du vérificateur dans tous les chiffres, grille d'évaluation comprise (§12.5) : les chiffres sont recalculés à partir des verdicts en vigueur, et la correction est publiée (§13.3). Pour le service de l'organisateur, aucun verdict individuel n'est modifié sur une contestation de l'organisateur lui-même : les verdicts de ce service ne changent que par une règle corrigée appliquée à tous les services (§9.6).

9.5. **Publication des contestations.** Chaque contestation est publiée intégralement avec sa suite, dès qu'elle est tranchée : le texte de la contestation, la réponse de l'organisateur avec sa justification, et le verdict, maintenu ou modifié. Il en va ainsi que le verdict change ou non. Pour chaque service, le nombre de contestations reçues, le nombre de verdicts modifiés et le nombre de verdicts maintenus sont publiés à côté des chiffres du service et tenus à jour après la publication ; à la publication, les trois nombres valent zéro.

9.6. **Règles corrigées.** Quand une contestation, ou toute autre réclamation motivée, montre qu'une **règle** du vérificateur est fausse (une définition, un seuil, une lecture appliquée à toutes les affirmations d'un type), la règle est corrigée pour tous les services : la vérification est relancée sur toutes les affirmations de l'édition, avec le même moteur et les mêmes réglages, et tous les chiffres sont recalculés. La correction est publiée avec sa justification, consignée comme écart (§5.3) et inscrite au registre des corrections (§13.3). Une règle n'est jamais corrigée pour un seul verdict ni pour un seul service.

9.7. **Erreur de l'instrument.** L'erreur du vérificateur est établie par le matériel de validation de la méthode : l'étalonnage des motifs sur la base de problèmes de Lichess (§10, `CALIBRATION.md`) et la validation de l'extraction (§7.7, `EXTRACTION_VALIDATION.md`). L'un et l'autre sont publiés avec chaque édition, comme propriétés de l'instrument (§12.4).

## 10. Étalonnage du vérificateur

10.1. Avant toute mesure, le vérificateur figé est étalonné sur la base publique de problèmes de Lichess (versée au domaine public), dont les problèmes portent des étiquettes de thème attribuées indépendamment du présent banc d'essai.

10.2. **Procédure.** L'étalonnage se fait le jour du tour de la balise, sur la version du code dont l'empreinte a été préenregistrée : il est impossible de régler l'outil sur l'échantillon employé. Avec la graine, l'outil tire 100 problèmes par thème correspondant à un type d'affirmation ou à un motif (par exemple `fork` → fourchette, `pin` → clouage, `skewer` → enfilade, `discoveredAttack` → attaque à la découverte, `doubleCheck` → échec double, `capturingDefender` → élimination du défenseur, `deflection` → déviation, `attraction` → attraction, `trappedPiece` → pièce piégée, `backRankMate` → dernière rangée, `intermezzo` → coup intermédiaire, `xRayAttack` → rayons X, `interference` → interception, thèmes de mats nommés → schéma de mat, `hangingPiece` → pièce en prise, `mateIn1` à `mateIn5` → mat ; dans la base de Lichess, `mateIn5` signifie un mat en cinq coups **ou plus**). La correspondance complète est publiée dans `CALIBRATION.md`. Pour chaque problème, le thème est formulé comme une affirmation portant sur les trois premiers coups du camp qui résout (l'enregistrement du problème commence par le coup de l'adversaire ; un motif est reconnu s'il apparaît sur l'un de ces trois coups) et soumis au vérificateur.

10.3. **Résultats publiés.** Pour chaque motif : la part des problèmes étiquetés que le vérificateur juge vrais (taux d'accord), avec son intervalle à 95 % ; et, sur un lot témoin où le thème ne figure pas parmi les étiquettes, la part que le vérificateur juge vraie. Les étiquettes ne sont pas exhaustives — un problème non étiqueté peut tout de même contenir le motif — si bien que ce second chiffre est publié à titre indicatif, pas comme un taux d'erreur.

10.4. **Conséquence.** Un motif n'est jugé lors d'une édition que si (a) son taux d'accord (lecture large) atteint au moins 80 % et (b) sa lecture **stricte** se déclenche sur au plus 20 % d'un second lot témoin, fait de problèmes étiquetés d'**autres** thèmes de motif. Sinon, ses affirmations sont consignées comme invérifiables, et le rapport le signale. Raison de (b) : un taux d'accord élevé peut venir d'une définition qui se déclenche partout ; une définition qui se déclenche aussi sur plus d'un problème sur cinq étiqueté d'un autre motif ne distingue pas ce motif, et ses verdicts « vrai » créditeraient les textes pour rien. C'est la lecture stricte qui compte, puisqu'un motif qui ne tient que selon la lecture large n'est pas jugé (`DEFINITIONS.md` §1). Le seuil de la règle (b) a été fixé avant la mesure du lot témoin « autres thèmes », pour qu'il ne puisse pas être choisi d'après les résultats. Le clouage est la seule exception à (a) et (b) : sa définition s'écarte délibérément de celle de l'étiqueteur de Lichess (le coup doit créer le clouage, et un pion cloué ne compte que si le clouage gagne quelque chose ; `DEFINITIONS.md` §4), si bien que les étiquettes de Lichess ne le mesurent pas. Les affirmations de clouage sont jugées, et les chiffres d'étalonnage du clouage sont publiés comme les autres, pour que l'écart entre sa définition et les étiquettes de Lichess reste visible. Les motifs sans thème de problème (batterie, surcharge) sont déclarés « non étalonnés ».

## 11. Couverture sur la référence commune

11.1. Aucune liste de « tous les motifs de la partie » n'existe : on ne peut donc pas y comparer un service. La couverture se mesure par rapport à une **référence commune** : pour chaque moment, la réunion des motifs que **l'un quelconque** des services mesurés y a correctement nommés.

11.2. Un motif correct est repéré par le triplet (partie, demi-coup, nom du motif), le demi-coup étant celui du coup commenté ; nommer deux fois le même motif au même moment ne compte qu'une fois. La référence se construit à partir des verdicts en vigueur (§9.4).

11.3. La couverture dépend des services mesurés : l'arrivée d'un service performant fait baisser celle de tous les autres. Elle ne se compare donc qu'à l'intérieur d'une même édition.

## 12. Chiffres publiés

12.1. Notations, pour un service *s*, à partir des verdicts en vigueur (§9.4) : *V*, *F*, *I* = nombres d'affirmations jugées vraies, fausses, invérifiables ; *X* = explications (textes portant sur un coup) contenant au moins une affirmation vraie ou fausse ; *X*<sub>F</sub> = celles qui en contiennent au moins une fausse ; *V*<sub>m</sub>, *F*<sub>m</sub> = affirmations vraies et fausses de type `motif` ; *M*<sub>s</sub> = ensemble des triplets de motifs corrects (§11.2) ; *R* = référence commune, réunion des *M*<sub>s</sub> de tous les services, restreinte aux parties que *s* a analysées ; *K* = toutes les affirmations produites par l'extraction (§7.3–7.4), doublons exceptés (§7.6) ; *K*<sub>u</sub> = les inexploitables ; *K*<sub>d</sub> = les désaccords ; *K*<sub>r</sub> = les retenues ; *K*<sub>i</sub> = les retenues de type interprétation. Seules les affirmations rattachées aux coups du camp analysé (§4.6) sont comptées.

12.2. **Chiffres, par service :**

| Chiffre | Formule |
|---|---|
| Précision | *V* / (*V* + *F*) |
| Part des explications contenant au moins une affirmation fausse | *X*<sub>F</sub> / *X* (explications jugées), publiée aussi sur l’ensemble des textes non vides |
| Taux de motifs faux | *F*<sub>m</sub> / (*V*<sub>m</sub> + *F*<sub>m</sub>) |
| Couverture sur la référence commune | \|*M*<sub>s</sub>\| / \|*R*\| |
| Motifs corrects nommés (distincts) | nombre de noms de motifs distincts parmi les affirmations de motif jugées vraies |
| Part d'affirmations inexploitables | \|*K*<sub>u</sub>\| / \|*K*\| |
| Part d'affirmations en désaccord | \|*K*<sub>d</sub>\| / \|*K*\| |
| Part d'affirmations d'interprétation | \|*K*<sub>i</sub>\| / \|*K*<sub>r</sub>\| |
| Part d'affirmations invérifiables | *I* / (*V* + *F* + *I*) |
| Voie d'entrée et mode de collecte | voie 1, 2, 3 ou 4 ; automatisé / assisté |

La clé d'une affirmation est son type suivi des champs qui l'identifient (position, pièces, cases, coups, nombres), telle que la définit `claim_key` dans `bench/extract/concordance.py`. Chaque chiffre est accompagné du nombre de parties et d'affirmations qui le fondent. Un rapport dont le dénominateur est nul s'affiche « n/d », jamais 0.

12.3. **Intervalles.** Les chiffres sont ceux de la collecte (§6.5). Chaque chiffre porte un **intervalle à 95 % calculé par bootstrap sur les parties**. Pour un service, les unités sont les parties où le service a au moins un texte non vide ou une affirmation ; chaque rééchantillon tire autant de parties qu'il y a d'unités, avec remise et sans strates. Sur chaque rééchantillon, le chiffre est recalculé à partir des effectifs cumulés sur les parties tirées ; la référence commune est calculée une fois, sur l'ensemble des affirmations, et reste la même d'un rééchantillon à l'autre. Un rééchantillon sur lequel le dénominateur du chiffre est nul est écarté. L'intervalle est formé des 2,5ᵉ et 97,5ᵉ centiles des valeurs rééchantillonnées, interpolés linéairement entre les statistiques d'ordre. Le nombre de rééchantillons est la valeur de configuration `bootstrap_resamples` (2 000 par défaut ; l'outil en tire au moins 2 000). Chaque chiffre a son propre générateur aléatoire, initialisé par l'entier que donnent les 12 premiers chiffres hexadécimaux du SHA-256 de `"<bootstrap_seed>|<service>|<passages>|<chiffre>"`, où `<passages>` vaut `1`, `<chiffre>` est le nom du chiffre dans `results.json` et `bootstrap_seed` une valeur de configuration (20261119 par défaut) : les intervalles sont reproductibles. Un chiffre sans valeur ne porte pas d'intervalle. `results.json` consigne le nombre de rééchantillons, la graine, l'unité de rééchantillonnage et le fichier de verdicts utilisé.

12.4. Les résultats de l'étalonnage (§10) et la validation de l'extraction (§7.7) sont publiés à côté, comme propriétés de l'instrument de mesure (§9.7), avec le décompte des cas limites de chaque service (§9.3) et ses nombres de contestations reçues, de verdicts modifiés et de verdicts maintenus, tenus à jour après la publication (§9.5).

12.5. **Grille d'évaluation.** À côté des chiffres du §12.2, l'outil publie pour chaque service les mesures brutes d'une grille d'évaluation (`bench/analyse/grid.py`, écrites dans `grid.json` pour les mesures brutes, `grid.md` pour le tableau et ses notes, et `grid_details.json` pour chaque manque, cas par cas), calculées, comme tous les autres chiffres, à partir des verdicts en vigueur (§9.4), selon les mêmes règles pour tous les services ; le fichier ne nomme aucun service (ce que chaque service affiche à l'écran est lu par `bench/collect/conventions.py`). La grille ne donne que des mesures brutes : la conversion d'une mesure en note sur 100 et la pondération des critères se font hors de l'outil, par le lecteur, à partir des mesures publiées, si bien que chacun peut re-pondérer sans rien relancer (§1.5). Seules comptent les parties dont la collecte est allée à son terme pour le service.

12.6. **Unité commune.** Toute perte, tout écart et toute gravité d'étiquette s'expriment en **points de chance de gain** (de 0 à 100), par la conversion de Lichess du score du moteur : wp(*cp*) = 50 + 50 × (2 / (1 + e<sup>−0,00368208 × *cp*</sup>) − 1), *cp* en centièmes de pion du point de vue du camp nommé, borné à ±2 000. Raison : les services emploient des moteurs à des échelles différentes, et un pion pèse peu dans une position déjà gagnée (+8 contre +9) et beaucoup dans une position équilibrée (0 contre +1) ; les points de chance de gain traitent les deux de la même façon.

12.7. **Erreur du joueur.** Un coup du camp analysé (§4.6) est une **erreur** quand il fait baisser la chance de gain de ce camp d'**au moins 10 points** (le seuil « erreur » de Lichess). La baisse vaut wp(meilleur coup) − wp(coup joué), les deux scores venant de la **même** recherche (Stockfish 18, profondeur 20, avec le contrôle à profondeur 26 d'une partie décidée, `DEFINITIONS.md` §2). Les mêmes erreurs servent à tous les services, qu'ils les commentent ou non : le volume de ce que dit chaque service devient comparable, et aucun service n'est jugé sur les seuls coups qu'il a choisi de commenter. Une erreur est **commentée** quand le service a écrit un texte pour ce coup.

12.8. **Écarts d'évaluation.** I.3 et II.3 comparent ce qu'un service dit de la position avec le moteur, sous forme d'écart en points de chance de gain :

- un chiffre d'évaluation (« un avantage de 2,1 ») : |wp(valeur annoncée) − wp(évaluation du moteur)| ;
- un chiffre de perte (« tu perds 1,3 ») : |wp(meilleur − perte selon le moteur) − wp(meilleur − perte annoncée)|, *meilleur* étant le score du meilleur coup selon le moteur ;
- une appréciation en mots : 0 si l'évaluation du moteur tombe dans la plage du mot, sinon l'écart à la borne la plus proche de la plage. Plages, en pions pour le camp nommé : gagnant ≥ +3 ; avantage ≥ +1 ; léger avantage de +0,3 à +1,5 ; égalité de −1 à +1 ; légèrement moins bien de −1,5 à −0,3 ; moins bien ≤ −1 ; perdant ≤ −3 ;
- un chiffre affiché à l'écran (en points de chance de gain ou en pions, selon ce qu'affiche le service) : |valeur affichée − wp(score du moteur)|, avant ou après le coup selon ce que montre le service ; le point de vue (celui des Blancs, ou celui du camp qui a joué) est celui qui donne au service l'écart médian le plus faible.

Mots et chiffres sont traités de la même façon : un écart, pas un verdict vrai ou faux.

12.9. **I. Richesse : ce que l'explication apprend.** Seules les affirmations justes comptent.

| Critère | Mesure | Seuil et raison |
|---|---|---|
| I.1 Couverture | Somme des baisses des erreurs commentées / somme des baisses de toutes les erreurs (%) | Pondérée par la baisse : laisser une gaffe sans explication coûte plus au lecteur que taire une petite imprécision. |
| I.2 Bon coup | Par erreur commentée : **0** si aucun coup meilleur n'est nommé ; **50** si un coup meilleur est nommé (affirmation de meilleur coup ou de coup meilleur jugée vraie, ou coup de solution affiché à l'écran à 0,3 pion au plus du meilleur coup du moteur) ; **100** si, en plus, la réponse qui punit est nommée (affirmation de réponse jugée vraie), ou une affirmation de mat sur le coup nommé est jugée vraie, ou le texte écrit une suite légale, après le coup nommé ou après le coup joué, dont les deux premiers coups sont chacun à 0,3 pion au plus du meilleur coup du moteur. Moyenne sur les erreurs commentées (de 0 à 100). | 0,3 pion : l'écart habituel entre deux bons coups. Deux coups contrôlés : une suite légale mais mauvaise enseigne une idée fausse ; contrôler plus loin mesurerait surtout l'horizon du moteur, pas l'explication. Un mat vrai sur le coup nommé le justifie à lui seul. |
| I.3 Coût | Part des erreurs commentées pour lesquelles au moins une évaluation donnée à ce coup (chiffre dans le texte, chiffre à l'écran ou appréciation en mots) est à **5 points** au plus du moteur (§12.8) | 5 points : à peu près la différence entre « légèrement mieux » et « mieux » dans une position équilibrée ; une tolérance plus fine récompenserait le bruit du moteur. |
| I.4 Faits sur l'échiquier | Part des erreurs commentées avec au moins une affirmation jugée vraie sur l'échiquier (matériel, pièce en prise, menace, échec…), hors coups du moteur (meilleur coup, coup meilleur, réponse), hors motifs et hors évaluations | C'est le « pourquoi » de l'erreur ; les coups du moteur comptent en I.2, les motifs en I.5, les évaluations en I.3. |
| I.5 Tactiques | Tactiques nommées / tactiques présentes aux erreurs du joueur (%) | « Présente » = trouvée, dans le coup joué, le meilleur coup du moteur ou la réponse du moteur, par un détecteur de motif qui franchit la barrière d'étalonnage (§10.4 : au moins 80 % des problèmes étiquetés trouvés, au plus 20 % de fausses alertes strictes sur les problèmes d'autres thèmes), en lecture stricte seulement. Une tactique = un coup : quand un coup porte plusieurs motifs, en nommer un suffit, mais un mat doit être nommé comme un mat (nommer le schéma de mat est facultatif). Une tactique est nommée quand le texte la nomme ou qu'une affirmation de motif sur ce coup est jugée vraie. Lu sur toutes les erreurs, commentées ou non (une erreur non commentée ne nomme rien) ; le même rapport sur les moments que le service a commentés est publié comme chiffre secondaire, car sa base dépend du service. |

12.10. **II. Exactitude : le lecteur peut-il s'y fier.**

| Critère | Mesure | Seuil et raison |
|---|---|---|
| II.1 Précision | Affirmations jugées vraies / affirmations jugées vraies ou fausses (%), évaluations exceptées | Publiée pour information, **non notée** : elle compte les mêmes erreurs que II.2 et récompense le fait d'en dire peu. Toujours montrée à côté du volume (§12.11). |
| II.2 Erreurs | Affirmations jugées fausses sur tous les coups commentés (coups, faits, motifs ; évaluations exceptées, elles relèvent de II.3), plus les coups de solution affichés à l'écran à plus de 0,3 pion sous le meilleur coup du moteur, par partie collectée | Tous les coups commentés et pas seulement les erreurs : réduit aux erreurs, le critère donne de 0 à 0,3 erreur par partie à tous les services et ne les distingue pas. |
| II.3 Fidélité | Écart médian (§12.8), en points de chance de gain, entre ce que le service dit de la position (chiffres dans le texte, chiffres à l'écran, appréciations en mots) et Stockfish 18 à profondeur 20 | La médiane, pour que quelques positions décidées, où les échelles saturent, ne pèsent pas sur le résultat. |
| II.4 Étiquettes | Part des étiquettes de gravité affichées sur les coups commentés dont la classe correspond à la perte réelle, avec **un cran de tolérance**, selon **l'une ou l'autre** convention : baisse de chance de gain (moins de 5 : pas de faute ; 5 à 10 : imprécision ; 10 à 15 : erreur ; 15 ou plus : gaffe) ou pions perdus (moins de 0,2 ; 0,2 à 0,5 ; 0,5 à 1,5 ; 1,5 ou plus ; une comparaison où intervient un mat est dans la classe la plus haute) | L'une ou l'autre convention : chaque service étiquette selon sa propre logique ; les juger tous selon une seule convention pénaliserait un choix, pas une erreur. Les étiquettes positives (« bon », « meilleur », « excellent »…) sont dans la classe sans faute ; les mots d'étiquette reconnus sont listés dans `LABEL_CLASS`. |

12.11. **Volume**, publié à côté de la grille et non noté : les erreurs tues ; les tactiques manquées (présentes et non nommées, §12.9 I.5) ; les affirmations jugées ; et les **affirmations analytiques**, c'est-à-dire les affirmations jugées aux erreurs du joueur qui ajoutent quelque chose à la simple description du coup joué ou du coup du moteur, avec le nombre de fausses parmi elles. Ne sont pas analytiques : nommer le meilleur coup du moteur, un coup meilleur ou la réponse de l'adversaire sans rien d'autre ; redire le coup joué (une prise, un échec ou un mat que sa notation montre déjà, la pièce sur la case où elle vient d'aller). Le nombre de fausses empêche un service qui appose « le meilleur coup est X » à chaque coup de passer pour riche. Le tableau publié montre le volume d'abord et la précision en dernier : un service peut être irréprochable en disant peu.

## 13. Dossiers des éditeurs, contestations et corrections

13.1. **Le dossier de l'éditeur.** Rien n'est envoyé à un éditeur avant la publication : aucun éditeur ne voit ses propres résultats, ni ceux d'un autre service, avant qu'ils soient publics. Le jour de la publication, chaque éditeur reçoit un seul message avec son dossier : les chiffres de son service, et chaque phrase jugée fausse, avec son certificat. Le message indique où se télécharge toute la preuve publiée (§14.1) et où envoyer une contestation. Le service de l'organisateur est publié le même jour que tous les autres.

13.2. **Contestations.** À partir de la publication, sans limite de date, tout éditeur et tout lecteur peuvent envoyer :

- des **contestations motivées de verdicts**, chacune désignant l'affirmation et expliquant, échiquier à l'appui, pourquoi le verdict est faux ; l'organisateur les examine toutes, et chacune est publiée intégralement avec sa suite (§9.4, §9.5) ;
- des **réclamations motivées portant sur une règle** (une définition, un seuil, une lecture appliquée à toutes les affirmations d'un type) ; une règle dont la réclamation montre qu'elle est fausse est corrigée pour tous les services (§9.6) ;
- des **signalements de défaut de collecte** (le texte enregistré diffère de ce qu'affiche le service, la partie n'est pas arrivée intacte, incident technique) ; l'organisateur les examine et peut écarter les explications touchées ; la décision est publiée avec son motif ; aucune nouvelle collecte n'a lieu, chaque service étant collecté une seule fois par édition (§6.5).

Un éditeur peut aussi envoyer, à tout moment, une **déclaration** de 300 mots au plus, publiée telle quelle à côté des résultats du service, avec sa date.

13.3. **Corrections publiques.** Quand une contestation modifie un verdict, quand une règle est corrigée ou quand des explications sont écartées, les chiffres publiés sont corrigés publiquement. La page des résultats porte un **registre des corrections** daté : pour chaque correction, sa date, ce qui a changé, pourquoi, et l'ancienne et la nouvelle valeur de chaque chiffre touché. Les fichiers de données corrigés sont publiés à côté des fichiers d'origine, qui restent téléchargeables. À la publication, le registre des corrections est vide.

13.4. Le silence ne vaut pas accord : un service pour lequel aucune contestation n'est arrivée est signalé tel quel (« aucune contestation reçue »).

## 14. Publication

14.1. **Public** : le présent protocole et `DEFINITIONS.md` dans les versions appliquées ; le préenregistrement et son empreinte ; l'empreinte de la version de l'outil exécutée (§9.1) ; le tour de la balise et le résultat du tirage (liste des parties, camps et empreintes de sélection) ; les textes bruts et les captures (données personnelles masquées ; §14.6 pour les services dont les conditions interdisent de reproduire ce qu'ils produisent) ; chaque affirmation, verdict et certificat ; les affirmations inexploitables et leur motif ; le décompte des cas limites par service (§9.3) ; chaque contestation avec sa suite, et les décomptes par service (§9.5) ; les règles corrigées, avec leur justification (§9.6) ; le registre des corrections et les fichiers de données corrigés, à côté des fichiers d'origine (§13.3) ; les statistiques et leurs intervalles ; les résultats de l'étalonnage et la validation de l'extraction ; le rapport de reproductibilité (§9.2) ; l'empreinte du dernier événement du journal, et le journal ; les écarts ; les déclarations des éditeurs ; les commentaires des éditeurs sur le préenregistrement et leurs réponses (§5.2) ; pour chaque service, l'offre gratuite employée (sans compte ou compte gratuit) ou la formule décidée (§6.7) ; les coûts directs, avec chaque montant (§2.1) ; les services non mesurés, chacun avec sa raison (§3.4, §3.5, §6.7).

14.2. **Non public** : le code de l'outil, vérificateur et consignes d'extraction compris, dont les empreintes sont publiques (§14.3) ; les enregistrements d'écran des séances assistées (conservés par l'organisateur) ; les identifiants de comptes et les données de paiement.

14.3. **Pourquoi l'outil est privé.** Un vérificateur public serait un filtre gratuit que n'importe quel service fondé sur un modèle de langage pourrait brancher sur son produit pour retirer ses propres erreurs avant affichage ; on mesurerait alors le filtre et non les services, et l'édition suivante perdrait tout son sens. L'empreinte de la version exécutée est publiée au préenregistrement (§9.1). La confiance repose alors sur les certificats publiés — chaque verdict se recontrôle à la main, sans l'outil —, sur le tirage reproductible, sur le journal chaîné et sur les contestations ouvertes à tous après la publication, avec des corrections publiques et datées. Ce que cela ne couvre pas est dit au §15.1.

14.4. **En tête de toute publication.** Toute publication des résultats indique, en tête : que l'organisateur exploite l'un des services mesurés, qu'elle nomme, et qu'il a conduit la mesure lui-même ; et comment vérifier chaque chiffre, c'est-à-dire où se télécharge la preuve publiée et comment un verdict se recontrôle à la main à partir de son certificat, sur un échiquier et avec le moteur public aux réglages publiés ; et où envoyer une contestation (§13.2).

14.5. **Qui publie.** L'organisateur publie les résultats, le jeu de données et tout article, quels que soient les résultats, y compris s'ils sont défavorables à son propre service.

14.6. **Textes non reproduits.** Quand les conditions d'un service interdisent de reproduire ce qu'il produit, les textes recueillis sur ce service, les citations qui en sont tirées et ses captures ne sont pas publiés ; le préenregistrement nomme ces services. Tout le reste est publié pour eux comme pour les autres : les chiffres et, pour chaque affirmation, son type et les champs qui l'identifient (position, pièces, cases, coups, nombres), son verdict et son certificat. Pour un tel service, le lecteur peut recontrôler chaque verdict sur l'échiquier, mais pas que le service a bien écrit la phrase. L'éditeur reçoit son dossier complet, textes compris (§13.1), et peut le contester (§13.2).

## 15. Limites et biais connus

15.1. **L'organisateur est juge et partie.** L'organisateur conçoit la méthode, l'exécute, tranche les contestations et exploite l'un des services mesurés. Parades : les trois garde-fous du §2.4 (la preuve publiée, qui permet de recontrôler chaque verdict à la main ; les contestations ouvertes à tous après la publication, chaque contestation étant publiée intégralement avec sa suite et chaque correction étant publique et datée ; les cas limites comptés à part) ; tirage sur une balise publique ; préenregistrement daté, publié avec son empreinte avant toute collecte ; mêmes règles pour tous les services, et aucun code d'un service mesuré dans l'outil, celui de l'organisateur compris ; règle corrigée appliquée à tous les services ; aucun verdict du service de l'organisateur modifié sur sa propre contestation. Risque résiduel : le choix des types d'affirmation et des motifs, comme la rédaction des définitions, peut avantager le genre d'explication qu'écrit le service de l'organisateur ; l'outil est privé, si bien que l'exécution elle-même ne peut être rejouée par personne d'autre, et que seuls les verdicts se recontrôlent, un par un ; l'organisateur a mis au point son service en connaissant la méthode ; les éditeurs n'ont pas vu leurs résultats avant la publication, si bien qu'une erreur qu'un éditeur aurait relevée est publiée telle quelle, n'est corrigée qu'après une contestation, et qu'un lecteur des premiers chiffres peut ne jamais lire la correction ; et c'est l'organisateur qui tranche chaque contestation, le lecteur n'ayant pour contrôler cette décision que la contestation publiée intégralement.

15.2. **Les services évoluent.** Les résultats décrivent les services tels qu'observés pendant la fenêtre de collecte, par la voie et dans la langue consignées. Une mise à jour du modèle une semaine plus tard peut les changer. Chaque chiffre est publié avec ses dates.

15.3. **Non-déterminisme.** Un service fondé sur un modèle de langage peut donner un autre texte pour la même partie à une autre date. Les chiffres décrivent les textes recueillis, publiés avec leur date ; la stabilité d'un service dans le temps n'est pas mesurée. Les extracteurs tournent à température 0, sans garantie absolue de sorties identiques ; la règle d'accord entre deux fournisseurs en limite l'effet.

15.4. **Gratuit ou payant.** Les chiffres valent pour l'offre gratuite de chaque service à la date de collecte, non pour ses formules payantes. Un service mesuré sur une formule décidée au préenregistrement est publié avec la mention de cette formule (§6.7).

15.5. **Parties rejouées.** Les voies 2 et 3 rejouent une partie sur le service, et la voie 4 la rejoue sur Lichess entre deux comptes BOT ; le service peut la traiter autrement qu'une partie réellement jouée par son utilisateur (pendule, classements, profil de l'adversaire absents ou différents).

15.6. **Extraction.** Les textes difficiles à découper — longs, allusifs, mal construits — produisent davantage d'affirmations inexploitables, et une erreur grossière sur l'échiquier peut devenir « inexploitable » plutôt que « fausse » (§7.5). Les rapports d'ensemble, non rattachés aux coups, peuvent être plus difficiles à aligner.

15.7. **Horizon du moteur.** À profondeur fixe, certaines affirmations ne se tranchent pas ; elles restent invérifiables ou deviennent des cas limites, sans verdict forcé.

15.8. **Corpus.** Parties Lichess de 800 à 2399, en blitz et en rapide : ni partie lente, ni bullet, ni partie de maîtres, ni partie à la pendule sur l'échiquier. Les résultats peuvent ne pas s'y transposer.

15.9. **Langue.** Les textes sont recueillis en anglais quand c'est possible ; un service peut être meilleur dans une autre langue.

## 16. Gestion des versions

16.1. Le protocole est versionné (majeure.mineure.correctif). Une version majeure change ce qui est mesuré ou la manière de calculer un chiffre ; une mineure ajoute un chiffre, un type d'affirmation ou une catégorie de services ; un correctif reprend la rédaction sans rien changer à la mesure.

16.2. Chaque édition cite la version du protocole et celle de `DEFINITIONS.md` qu'elle applique, ainsi que leurs empreintes. Rien ne change en cours d'édition ; un écart nécessaire est consigné comme tel (§5.3).

16.3. Chaque changement entre deux éditions figure dans un historique daté avec sa justification, y compris les commentaires reçus des éditeurs et la réponse qui leur a été faite. Les chiffres d'éditions de versions majeures différentes ne sont pas présentés comme une série chronologique.

---

## Annexe A — Déclaration de confidentialité de l'opérateur (modèle)

Je soussigné(e), [nom complet], agissant en qualité d'opérateur pour l'édition [identifiant] du banc d'essai de la fiabilité des explications, déclare :

1. ne divulguer, copier, publier ni employer à d'autres fins que ce banc d'essai le code de l'outil, ses consignes d'extraction, les résultats intermédiaires, les résultats des éditeurs avant publication, ni aucun identifiant qui me serait confié ;
2. ne transmettre aucun de ces éléments à un éditeur, à un service mesuré ou à un tiers, pendant l'édition comme après ;
3. conserver ces éléments sur les seuls appareils employés pour le banc d'essai, et les supprimer ou les restituer à l'organisateur à la fin de l'édition ;
4. rester tenu(e) par ces obligations sans limite de durée après la fin de mon rôle, sauf pour ce que le protocole rend public.

Fait à [lieu], le [date]. Signature.

## Annexe C — Extensions de développement du corpus (hors édition)

Ces règles servent aux runs de développement ; elles ne remplacent pas les §4.4 et §4.7 et ne s'appliquent à aucune édition sans nouveau préenregistrement.

C.1. **Même corpus, autre collecte** (`py -m bench fork-run --from <run> --service <id>`). Un nouveau run reprend octet pour octet `corpus.jsonl` et `moments.jsonl` d'un run existant ; leurs empreintes sha256 sont vérifiées et journalisées (`forked_from`). Sert à collecter les mêmes parties dans une autre langue d'interface (identifiant du service suivi d'un suffixe de langue, `<service>-fr`).

C.2. **Corpus élargi** (`py -m bench draw-split --config configs/dev-elargi.json`). Quatre tranches de classement (moins de 1200, 1200-1599, 1600-1999, 2000 et plus ; les DEUX joueurs dans la tranche) × trois cadences (blitz, rapide, partie lente, selon le calcul du §4.4) × présence d'une finale. Une partie **atteint une finale** si, à un moment de sa ligne principale, l'échiquier ne porte plus que 6 pièces au plus hors pions et rois, les deux camps réunis. Dans chaque cellule, on garde les *n* parties d'empreinte `sha256(seed_bytes ‖ game_id)` la plus petite (règle du §4.5) : 3 par cellule en blitz et en rapide, 2 en partie lente, soit 64 parties. Le mois de la base est fixé dans la configuration AVANT le tirage.
