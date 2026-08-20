# Classement Elo

`server/app/elo.py` — module **pur** : aucun accès base, donc testable seul. L'application des résultats, elle, vit dans `GameRoom._apply_elo()`.

## Points ≠ classement

Deux notions distinctes, souvent confondues :

- **Les points** (`compute_points`) sont la mécanique interne d'une partie : ils récompensent la vitesse et alimentent l'ambiance du podium.
- **Le classement durable est l'Elo**, et lui seul apparaît au leaderboard.

Et à l'intérieur d'une partie, l'ordre d'arrivée se joue **d'abord au nombre de bonnes réponses** ; les points ne départagent que les ex æquo. Autrement dit : **la rapidité ne fait jamais passer devant quelqu'un qui a réussi plus de questions.** C'est `_rank_key()` dans `room.py`, et c'est une décision de glo du 28/07/2026.

## Le calcul

Une partie à N joueurs vaut les **N(N−1)/2 duels** correspondants : chaque joueur est comparé à chacun des autres (gagné / perdu / nul selon les places), et la somme est **divisée par (N−1)** pour qu'une partie à 8 pèse autant qu'un duel.

```python
expected = 1 / (1 + 10 ** ((rating_adverse − rating) / 400))
delta    = round(K × Σ(réel − attendu) / (N − 1))
```

| Constante (`config.py`) | Valeur | Rôle |
| --- | --- | --- |
| `ELO_START` | 1000 | rating de départ (aligné sur le `DEFAULT` de `schema.sql`) |
| `ELO_K_PROVISIONAL` | 48 | amplitude pendant la calibration |
| `ELO_PROVISIONAL_GAMES` | 10 | parties classées avant de passer au K normal |
| `ELO_K` | 32 | amplitude ensuite |
| `ELO_FLOOR` | 100 | plancher — un rating ne descend jamais en dessous |

Le gain dépend donc du classement **et** du niveau des adversaires : battre plus fort que soi rapporte plus. Le `delta` renvoyé est celui **réellement appliqué**, écrêtage au plancher compris — ce qui garantit que `elo_before + elo_delta` reconstitue toujours le rating affiché.

## Les deux invariants

1. **Une partie à moins de 2 joueurs n'est jamais classée.** `rate_game` renvoie un dict vide, `elo_before` et `elo_delta` restent `NULL`. Sans quoi on pourrait se forger un rating en jouant seul. Une partie sans la moindre question jouée est écartée de la même façon.
2. **L'ordre d'arrivée dans le salon ne départage jamais l'Elo.** `_rank_key()` ne contient aucune trace de `joined_at` ; les joueurs de clé identique sont de **vrais ex æquo** et comptent comme un nul. `joined_at` ne sert qu'à l'affichage, pour que la liste ne bouge pas au hasard.

Le regroupement des ex æquo se fait dans `elo.group_by_ties()`, appelé via `_elo_groups()` : il transforme la liste ordonnée en « places », chaque place contenant les joueurs à égalité.

## Application en fin de partie

`_apply_elo(conn)` est appelé **dans la même transaction** que l'insertion des `game_players`, dont il complète les colonnes `elo_before` / `elo_delta`, et met à jour `users.elo` et `users.elo_games`. Les valeurs remontent ensuite au client dans le message `game_over` — pour **tous** les joueurs du classement, pas seulement pour soi.

Depuis le 20/08/2026 l'écran de fin de partie s'en sert pour tout le monde : chaque marche du podium porte le rating d'après-partie et sa variation, et les lignes suivantes le rappellent dans leur ligne secondaire (`8/10 bonnes réponses · 1 024 Elo`) à côté de la pastille de delta. On voit donc d'un coup d'œil qui monte et qui descend, et pas seulement son propre sort. Rendu détaillé dans [[Client-front]].

Une partie non classée (solo) laisse `eloBefore` et `eloDelta` à `null` : l'écran n'affiche alors aucun Elo, seulement la mention « Partie solo — le classement Elo n'est pas impacté ».

Garde-fou : si des comptes ont été supprimés entre-temps et qu'il reste moins de deux joueurs notables, la partie n'est pas classée.

## Leaderboard

- **Depuis toujours** : tri sur `users.elo` — le rating courant fait foi.
- **Semaine / mois** : tri sur la **progression** `SUM(elo_delta)` des parties terminées de la période. Un rating instantané n'aurait pas de sens sur une fenêtre : il ne dirait rien de ce qui s'est passé pendant.

## Historique non rejoué

L'Elo est arrivé le 28/07/2026. Un `backfill_elo()` rejouant l'historique avait été écrit et testé, puis **retiré à la demande de glo** : tout le monde est reparti de 1000 à la mise en service. Les parties antérieures gardent leurs scores et leurs rangs, avec `elo_delta` à `NULL`.
