# Moteur de jeu

Tout tient dans `server/app/game/room.py`. Une `GameRoom` par partie, une tâche asyncio par partie, un `asyncio.Lock` pour sérialiser les mutations d'état.

## Le principe : le serveur fait foi

Le chronométrage est **serveur** (`time.monotonic()`), le timer affiché côté client est purement cosmétique. Une réponse arrivée après le délai est refusée par le serveur, quoi qu'affiche le navigateur. Même logique pour tout le reste : les restrictions d'hôte, l'élimination en Survie, la validité de l'index de réponse sont revérifiées à réception.

## Les phases

```
lobby ──start──▶ question ──(tous ont répondu | timeout)──▶ reveal ──4 s──▶ question…
                                                                  │
                                                          (plus de questions,
                                                       ou dernier survivant)
                                                                  ▼
                                                              finished
                                                                  │
                                                          play_again ──▶ lobby
```

## La boucle `run()`

```python
while True:
    if i >= len(self.questions):
        # classique : fini. Survie : recharger un lot inédit, sinon fini.
    phase = "question" ; broadcast(question)
    await wait_for(all_answered, timeout=timePerQuestion + 0.5)   # ANSWER_GRACE_SECONDS
    phase = "reveal"   ; broadcast(reveal = _score_question(i))
    await sleep(4.0)                                              # REVEAL_SECONDS
    i += 1
    if survival and len(alive) <= survival_threshold: break
```

Points à connaître :

- **`all_answered` est un `asyncio.Event` recréé à chaque question.** Le réutiliser ferait passer la question suivante instantanément.
- La demi-seconde de grâce (`ANSWER_GRACE_SECONDS`) absorbe la latence réseau : un clic à 29,9 s côté client arrive après 30 s côté serveur.
- « Tout le monde a répondu » ne compte que les joueurs **connectés**, et en Survie que les **vivants** (`_maybe_all_answered`). Une déconnexion en pleine question relance donc le test — sans quoi la partie attendrait un absent jusqu'au timeout.
- Toute la boucle est enveloppée d'un `try/except` qui journalise : une exception ne doit pas laisser un salon figé sans trace.

## Scoring

```python
compute_points(duration, elapsed, correct)
  = 0                                                   si faux ou pas de réponse
  = max(250, round(1000 × (duration − elapsed) / duration))   si juste
```

Réponse instantanée : 1000 points. Réponse au buzzer : le plancher, 250 (`config.POINTS_FLOOR`). Ces constantes vivent dans `config.py`, pas en dur dans la formule.

> **Les points ne classent pas.** Voir [[Classement-Elo]] : le rang se joue d'abord au nombre de bonnes réponses ; la vitesse ne départage que les ex æquo.

## Ordre des réponses propre à chaque joueur (20/08/2026)

Les quatre propositions sont envoyées à chacun dans un ordre tiré au sort et **mémorisé** pour la
durée de la question. Deux joueurs dans la même pièce ne peuvent plus s'échanger « c'est la C », et
aucune position ne devient un tell. Le mélange est fait serveur, l'index reçu du client est retraduit
avant d'être comparé à `correct_index` — voir [[Protocole-WebSocket]].

À ne pas confondre avec le mélange **déterministe** de `import_quiz_maison`, qui fixe une fois pour
toutes l'ordre stocké en base ; celui-ci s'applique par-dessus, à l'affichage, et change à chaque
partie.

## Les jokers (20/08/2026)

Quatre jokers par joueur et par partie, **un de chaque**, remis à neuf à chaque manche
(`PlayerState.reset_for_game`). Pas de capital durable : le stock reste symétrique, ce qui
permet à une partie avec jokers d'être **classée** comme les autres. L'hôte peut couper le
système (réglage `jokers`), mais pas le doser.

| Joker | Axe | Effet | Arbitré par |
| --- | --- | --- | --- |
| `fifty` — Moitié-moitié | sûreté | deux mauvaises réponses masquées chez soi | `_joker`, message privé `joker_hidden` |
| `double` — Double ou rien | risque | question juste = **2** bonnes réponses, fausse = **−1** | `_score_question` |
| `steal` — Braquage | agression | si la cible trouve et pas le voleur, sa bonne réponse change de camp | `_resolve_steals`, seconde passe du décompte |
| `shield` — Bouclier | parade | annule les jokers subis sur la question, l'assaillant perdant le sien | `_resolve_steals`, avant tout transfert |

Quatre règles de conception expliquent ces choix, et pas d'autres :

- **Aucun joker ne donne de points.** Le rang se joue au nombre de bonnes réponses ; un joker
  « points doublés » ne pourrait faire passer devant personne. Les trois agissent donc sur
  `correct_count` ou sur la capacité d'un adversaire à trouver la bonne réponse.
- **Aucun joker ne touche au chrono.** `run()` révèle pour tout le monde au même instant :
  un « +10 s » individuel obligerait les autres à patienter devant un écran mort. Le temps
  est le seul paramètre commun de la question, il reste intouchable.
- **Un joker se refuse plutôt qu'il ne se gâche.** Sur soi-même, sur une cible éliminée, ou
  après validation pour les trois jokers qui doivent la précéder : le serveur renvoie une
  `error` et le joker reste en main.
- **Un joker d'agression ne doit pas dépendre du moment où on le joue.** C'est la leçon du
  brouillage, remplacé le 20/08/2026 : il agissait sur l'écran de la cible, donc il fallait
  le poser **avant** qu'elle réponde. En duel l'adversaire répond en quelques secondes, et le
  joker devenait injouable — au point de passer pour cassé. Le braquage se résout au décompte
  (`_resolve_steals`), donc il se joue à n'importe quel instant de la question, y compris
  après avoir validé sa propre réponse et sur quelqu'un qui a déjà répondu.

**Le bouclier est la seule exception à « tout le monde voit qui dépense quoi »** (20/08/2026). Il
n'est ni diffusé à la table ni visible dans les `jokers` publics tant que la question dure : annoncé,
il ne serait qu'un panneau « ne m'attaquez pas », l'assaillant s'abstiendrait et n'y perdrait rien —
alors que toute sa valeur tient au fait que l'attaque parte quand même. Son porteur reçoit un
`joker_used` privé **et** une liste de joueurs privée, sans quoi il verrait son propre bouclier
encore en main et pourrait le rejouer. La table l'apprend au reveal, où `broadcast_players()`
resynchronise tout le monde. Posé pour rien, il est perdu : c'est un pari sur le moment où l'on va
être visé.

Le braquage ne se déclenche que si **la cible tient une bonne réponse et pas le voleur** — sinon le
joker est perdu, et le reveal le dit (`stealMissed` : cible sans butin, ou voleur qui avait trouvé
lui-même). C'est un pari à l'envers : on parie que l'autre sait et que soi non. Deux voleurs peuvent
viser la même victime « juste » ; chacun lui prend une bonne réponse, sans jamais la faire passer
sous zéro. Le décompte se fait en **deux passes** : la première établit qui a trouvé quoi, la seconde
seulement transfère, puisqu'un braquage a besoin de connaître le résultat des deux joueurs.

Deux arbitrages de glo (21/08/2026), après retours de terrain :

- **Le butin se braque.** « Tenir une bonne réponse », c'est avoir répondu juste **ou** avoir
  soi-même réussi son braquage : A braque B qui braque C → la bonne réponse de C finit chez A, en
  chaîne. La résolution boucle jusqu'à stabilité ; pas de cycle possible, on ne vole qu'en ayant
  faux soi-même, et un joueur qui a faux ne tient un butin qu'après un vol réussi. Un butin ne se
  prend qu'une fois — seule une victime qui a *répondu* juste peut nourrir plusieurs voleurs.
- **En Survie, un braquage qui aboutit sauve la vie de la mauvaise réponse.** Le joker exige d'avoir
  faux, et avoir faux coûte un cœur : sans ce refund il se punissait lui-même (« il enlève des cœurs
  quoi qu'il arrive »). On finit la question une bonne réponse en main, donc la vie est sauve — y
  compris en ressuscitant d'une élimination du même tour. Le surcoût d'un pari Double perdu reste
  dû (le pari portait sur *sa* réponse), et un braqueur revolé garde son refund : son vol a abouti.


Le malus du `double` **n'est pas plafonné à zéro** : sinon parier dès la première question
serait gratuit et il n'y aurait plus de pari. Un total de bonnes réponses peut donc être
négatif — c'est assumé, et c'est ce que le podium affiche. En Survie, un pari perdu coûte
**deux vies** (`config.JOKER_DOUBLE_LIVES_COST`) au lieu d'une, sans jamais descendre sous zéro.

## Les trois modes

### Classique
Un quiz choisi dans le catalogue. Les questions sont chargées, **mélangées**, puis tronquées à `questionCount`. `play_count` du quiz est incrémenté en fin de partie.

### Mix aléatoire
Quiz virtuel de 30 questions (`config.RANDOM_MIX_SIZE`) piochées dans tout le catalogue — ou dans les thèmes choisis. Chaque question porte un `theme` (le titre du quiz d'origine), affiché en pilule côté client. Le `GROUP BY lower(t.text)` dédoublonne les énoncés identiques présents dans plusieurs quiz.

### Survie
Dernier debout. Trois vies (`config.SURVIVAL_LIVES`), une mauvaise réponse **ou** un silence coûte une vie, à zéro le joueur est éliminé et devient spectateur (revérifié serveur : une réponse d'éliminé est refusée avec `eliminated`).

- Les questions arrivent **par lots** de 30 (`config.SURVIVAL_BATCH`), rechargés à la volée en excluant les énoncés déjà posés ; pool épuisé → fin de partie.
- Le nombre total de questions étant inconnu d'avance, `question.total` vaut `null` et le client masque le compteur « x / n ».
- Fin quand `len(alive) <= survival_threshold`, **seuil valant 1 à plusieurs et 0 en solo** — sans quoi une partie solo s'arrêterait avant d'avoir commencé.
- Classement : survivants d'abord, puis longévité (éliminé le plus tard), puis bonnes réponses, puis score.

Le choix du mode se fait dans le lobby, par `update_settings` — pas à la création de la partie (sauf `random: true` sur `POST /api/games`, qui pré-règle le Mix).

## Filtrage par thèmes

En Mix et en Survie, l'hôte peut restreindre les catégories. `_clean_categories` ne garde que les valeurs connues de `config.CATEGORIES` ; une liste vide ou invalide vaut `None`, c'est-à-dire « tous les thèmes ». Le pool est recompté avant acceptation (`_count_question_pool`) : un filtre qui ne laisserait aucune question est refusé (`no_questions`) plutôt qu'appliqué.

Les **trois** chargeurs (`_load_random_questions`, `_load_survival_questions`, `_load_more_survival_questions`) appliquent le filtre. En ajouter un quatrième sans le filtre casserait la restriction en cours de partie — c'est exactement le bug que couvre `scripts/e2e-themes.js`.

## Persistance

**Rien n'est écrit tant que la partie n'est pas finie.** `_persist_results()` fait tout dans une seule transaction : insertion des `game_players`, passage de `games` en `finished`, incrément du `play_count`, puis `_apply_elo()` qui complète `elo_before` / `elo_delta` et met à jour `users`. Le tout via `asyncio.to_thread`, pour ne pas bloquer les autres parties.

Conséquence assumée : **une partie interrompue ne laisse aucun score**. La purge la marque simplement `abandoned`.

## « Rejouer »

`play_again` (hôte) **crée une nouvelle ligne `games` avec le même code** — le code n'est pas unique en base. Le salon repasse en lobby, les joueurs déconnectés sont retirés, scores, vies et témoins « prêt » sont remis à zéro.

## Purge des salons

`manager.purge_loop()` tourne toutes les 60 secondes et supprime un salon qui est :

- **fini** depuis plus de 2 minutes (`ROOM_FINISHED_TTL`) ;
- **vide** dans le lobby depuis plus de 2 minutes ;
- **inactif** depuis plus de 30 minutes (`ROOM_INACTIVE_TTL`), quelle que soit la phase.

Les sockets sont fermées en 4005 et la partie non terminée passe en `abandoned`. `touch()` remet le compteur d'inactivité à zéro à chaque interaction — l'oublier dans un nouveau gestionnaire de message ferait purger des salons actifs.

## Réglages disponibles

| Réglage | Valeurs | Défaut |
| --- | --- | --- |
| `questionCount` | 5, 10, 15, 20 | 10 |
| `timePerQuestion` | 15, 30, 60 s | 30 |
| `quizId` / `randomMix` / `survival` | exclusifs | aucun quiz choisi |
| `categories` | sous-ensemble des 14 catégories, ou `null` | `null` (tous) |
| `jokers` | `true` / `false` | `true` |
