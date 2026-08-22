# Modèle de données

SQLite, cinq tables, schéma dans `server/app/schema.sql`, exécuté à chaque démarrage (`db.init_db()`). Tout est en `CREATE TABLE IF NOT EXISTS` : le fichier est donc idempotent, mais **il ne modifie jamais une table existante** — d'où le mécanisme de migration décrit plus bas.

## Les tables

### `users`
| Colonne | Détail |
| --- | --- |
| `username` | tel que saisi ; `username_norm` (minuscules) porte l'unicité |
| `code_hash` | bcrypt du code utilisateur — **le code en clair n'existe qu'une fois**, dans la réponse du register |
| `elo` | rating courant, défaut 1000 (doit rester aligné sur `config.ELO_START`) |
| `elo_games` | nombre de parties **classées** jouées — pilote le facteur K |
| `avatar_color` | couleur d'avatar, parmi les six de `avatar.COLORS` ; jamais `NULL` — attribuée à l'inscription par `avatar.default_color(username)` |
| `avatar_symbol` | symbole affiché à la place des initiales, parmi `avatar.SYMBOLS`, ou `NULL` |

### `quizzes`
`owner_id` → `users`. Le propriétaire est ce qui rend la provenance lisible : les quiz du corpus libre appartiennent au compte « OpenQuizzDB », le contenu maison au compte « Midi Quizz » (voir [[Corpus-de-questions]]). `play_count` s'incrémente en fin de partie, uniquement pour les parties jouées sur un vrai quiz (pas les modes Aléatoire/Survie).

### `questions`
`quiz_id` → `quizzes` **`ON DELETE CASCADE`**, `position` pour l'ordre, `answers` est un **tableau JSON de 4 chaînes** sérialisé en TEXT, `correct_index` contraint entre 0 et 3.

> `correct_index` ne doit jamais quitter le serveur avant le message `reveal`. C'est la contrainte anti-triche du projet ; l'ancien endpoint de détail qui l'exposait à l'auteur a été retiré le 06/08/2026.

### `games`
Une ligne par partie. `code` **n'est pas UNIQUE** : « Rejouer » crée une nouvelle ligne avec le même code (`_create_next_game`). L'unicité des salons actifs est portée par le dictionnaire du manager, en mémoire, pas par la base. `status` vaut `lobby`, `playing`, `finished` ou `abandoned` (posé par la purge). `question_count` est `NULL` en Survie, où le nombre de questions n'est pas connu d'avance.

### `game_players`
Clé primaire `(game_id, user_id)`. Porte le résultat individuel : `score`, `correct_count`, `rank`, plus `elo_before` et `elo_delta` — **`NULL` quand la partie n'est pas classée** (solo), ce qui permet aux requêtes de classement d'écarter ces lignes d'un simple `IS NOT NULL`.

### Index
`idx_games_code`, `idx_games_finished` (partiel, sur les parties terminées), `idx_gp_user`, `idx_questions_quiz`.

## Migrations : `db._migrate()`, et rien d'autre

`CREATE TABLE IF NOT EXISTS` n'ajoute aucune colonne à une table déjà créée. **Toute nouvelle colonne se greffe donc dans `_migrate()`**, en testant `PRAGMA table_info` avant l'`ALTER TABLE` :

```python
if "elo" not in _columns(conn, "users"):
    conn.execute(f"ALTER TABLE users ADD COLUMN elo INTEGER NOT NULL DEFAULT {config.ELO_START}")
    conn.execute("ALTER TABLE users ADD COLUMN elo_games INTEGER NOT NULL DEFAULT 0")
```

La migration de l'avatar (06/08/2026) va un cran plus loin que l'`ALTER TABLE` : elle **repasse sur les comptes existants** pour leur poser la couleur dérivée de leur pseudo, sans quoi toute la base serait restée sur le défaut `citron` et les salons monochromes.

`_migrate()` ne fait pas que greffer des colonnes : il finit par `_purge_retired_categories()`, qui
supprime les quiz des catégories sorties de `config.CATEGORIES` (`db.RETIRED_CATEGORIES`, « People »
depuis le 20/08/2026). Les questions suivent en cascade, les parties déjà jouées restent avec un
`quiz_id` à NULL. C'est un `DELETE` idempotent, rejoué à chaque démarrage : une base de prod se met
d'elle-même au niveau du code, sans intervention sur le VPS. Voir [[Corpus-de-questions]].

C'est le **seul** mécanisme de migration du projet : pas d'Alembic, pas de fichiers numérotés. Ajouter la colonne dans `schema.sql` **et** dans `_migrate()` — le premier sert aux bases neuves, le second aux bases existantes.

Il n'y a pas de descente de version : une migration se pense comme irréversible, d'où la sauvegarde manuelle avant toute opération sensible en prod (voir [[Deploiement-et-exploitation]]).

## Supprimer un compte : jamais de lignes orphelines (leçon du 22/08/2026)

Une première suppression de compte (20/08) avait **conservé les lignes `game_players`** du joueur,
orphelines — possible parce que `PRAGMA foreign_keys` est un réglage *par connexion*. **Ce choix
s'est retourné contre nous en 48 heures** : `users.id` est un `INTEGER PRIMARY KEY` sans
`AUTOINCREMENT`, SQLite **recycle** donc le plus grand id libre, et le compte suivant a hérité de
l'id supprimé — et avec lui de **tout l'historique orphelin** dans son profil `/me` (26 parties
affichées, 3 réelles).

Règle depuis le 22/08 (arbitrage glo, deuxième suppression) : **une suppression emporte le compte et
ses lignes `game_players`**. Les parties où d'autres ont joué restent ; une partie hébergée qui n'a
plus aucun joueur est supprimée ; un `games.host_id` qui pointerait sur le compte disparu est
réaffecté à un joueur restant de la partie — `host_id` d'une partie finie n'est lu par aucune
logique. À l'issue, `PRAGMA foreign_key_check` doit rendre **zéro violation**.

L'alternative propre reste l'anonymisation (pseudo neutre, hash invalidé, `elo_games` à 0) : l'id
reste occupé, rien n'est orphelin, et l'historique des autres joueurs est intégralement préservé.

## Connexion

`db.connect()` ouvre avec `timeout=10`, `check_same_thread=False` et `row_factory = sqlite3.Row` (accès par nom de colonne), et active `PRAGMA foreign_keys = ON` — les cascades ne fonctionnent pas sans. Le mode WAL est posé une fois, dans `init_db()`.

`check_same_thread=False` s'explique par le threadpool anyio : une même connexion peut être ouverte, utilisée et fermée sur trois threads différents. L'usage reste strictement séquentiel, donc sans danger.

## Reset et sauvegarde

```bash
docker compose exec server sh -c 'rm -f /app/data/quizz.db*'   # base de dev, puis re-seed
docker compose exec server python -m app.seed                  # jeu de démo
```

En production, la copie cohérente se fait par `VACUUM INTO` — jamais un `cp`, qui attraperait un fichier en cours d'écriture et laisserait le `-wal` de côté. Détails dans [[Deploiement-et-exploitation]].
