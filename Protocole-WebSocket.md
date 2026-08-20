# Protocole WebSocket

Point d'entrée unique : **`/ws/game/{code}`** (`server/app/game/ws.py`). Les types sont déclarés des deux côtés — `ServerMessage` / `ClientMessage` dans `client/src/lib/types.ts`, validation légère côté serveur dans `room.py` / `ws.py`.

> **Toute évolution du protocole se fait des deux côtés dans le même changement.** Un message ajouté d'un seul côté est une régression silencieuse : le client ignore ce qu'il ne connaît pas.

## Handshake

1. Le client ouvre la socket. **Aucun token dans l'URL** — il finirait dans les access logs uvicorn et Cloudflare.
2. Il envoie en **premier message** `{"type": "auth", "token": "…"}`. Le serveur attend au plus 5 secondes (`config.WS_AUTH_TIMEOUT`).
3. Token invalide ou absent → message `error` puis fermeture **4001**.
4. Salon inconnu (jamais créé, ou purgé) → fermeture **4004**.
5. Sinon **la connexion vaut inscription** : `handle_join` ajoute le joueur et lui envoie un `joined` portant un snapshot complet.

## Reconnexion

Une nouvelle socket du même utilisateur **remplace** l'ancienne : l'ancienne est fermée avec le code **4000**, que le client ignore volontairement (il ne tente pas de se reconnecter — c'est un autre onglet qui a pris la main).

À chaque (re)connexion, le serveur renvoie un `joined` complet : phase, joueurs, réglages, question courante avec son `elapsed`, réponse déjà donnée, classement final le cas échéant, et `jokerState` — les réponses écartées par un moitié-moitié, le pari en cours, les secondes de brouillage restantes. **Un F5 en pleine partie reprend donc exactement où on en était**, timer resynchronisé et joker payé non perdu.

Côté client (`lib/ws.ts`), la reconnexion automatique est en backoff exponentiel 500 ms → 5 s. Les codes 4001, 4003, 4004 et 4005 sont **fatals** : pas de nouvelle tentative, le store passe en `ended` avec la raison.

## Codes de fermeture applicatifs

| Code | Sens | Le client réessaie ? |
| --- | --- | --- |
| 4000 | socket remplacée par une connexion plus récente | non (silencieux) |
| 4001 | token invalide ou expiré | non |
| 4002 | départ volontaire (message `leave`) | non |
| 4003 | partie déjà commencée — arrivée trop tard | non |
| 4004 | salon inconnu | non |
| 4005 | salon purgé | non |

## Messages serveur → client

| Type | Quand | Charge utile |
| --- | --- | --- |
| `joined` | à chaque (re)connexion | `you {id}`, `state` (snapshot complet) |
| `players` | arrivée, départ, prêt, réponse | `players[]`, `hostId` |
| `settings_updated` | l'hôte change un réglage | `settings` complet |
| `question` | début de question | `index`, `total`, `text`, `answers[4]`, `theme`, `duration` |
| `answer_ack` | réponse enregistrée (au seul répondant) | `questionIndex` |
| `player_answered` | quelqu'un a répondu | `playerId` — **pas** la réponse |
| `reveal` | fin de question | `correctIndex`, `results[]` (avec `doubled`), `ranking[]` |
| `game_over` | fin de partie | `durationSec`, `questionsPlayed`, `ranking[]` avec Elo |
| `lobby_reset` | « Rejouer » | `players[]`, `settings`, `hostId` |
| `joker_hidden` | **privé** — moitié-moitié joué | `questionIndex`, `hidden[2]` |
| `joker_scrambled` | **privé** — reçu par la cible d'un brouillage | `questionIndex`, `seconds`, `fromId` |
| `joker_used` | diffusé — un joker vient d'être joué | `playerId`, `kind`, `targetId` (null hors brouillage) |
| `error` | refus ou incident | `code`, `message` (français, affichable tel quel) |

Un joueur (`players[]`) porte `id`, `username`, `avatarColor`, `avatarSymbol`, `ready`, `connected`, `score`, `correctCount`, `lives`, `answered`, `jokers[]` (ceux qui lui restent — **publics**, savoir ce qu'il reste aux autres fait partie de la stratégie) ; une ligne de `ranking[]` porte `rank`, `playerId`, `username`, `avatarColor`, `avatarSymbol`, `score`, `correctCount`, `lives`, plus `eloBefore`/`eloDelta` sur le classement final. L'avatar est **relu en base à chaque (re)connexion** (`handle_join`) : un changement pendant une partie en cours ne se voit qu'à la socket suivante.

**`correctIndex` n'apparaît que dans `reveal`.** C'est l'invariant anti-triche : ni `question`, ni le snapshot `joined`, ni aucun payload REST ne le portent avant.

**Le moitié-moitié ne l'affaiblit pas** : `joker_hidden` nomme **deux mauvaises** réponses, tirées au sort par le serveur parmi les trois fausses. Savoir que deux réponses sont fausses ne dit pas laquelle est juste — il en reste deux. Le tirage se fait serveur, le client n'a jamais de quoi le refaire.

`reveal` porte en plus, par joueur, `doubled` (le pari était engagé) et `livesLost` (vies réellement retirées, 0 hors Survie). Sans `doubled`, un joueur qui perd une bonne réponse sur un pari raté serait incompréhensible pour les autres. `livesLost` a été ajouté le 20/08/2026 après un bug de terrain : **le client écrivait « −1 vie » en dur**, si bien qu'un pari perdu à deux vies s'affichait comme un simple faux et paraissait sans effet. Le coût d'un pari est une règle de jeu : elle est arbitrée serveur, le client se contente de l'afficher.

Le `ranking[]` de `reveal` est envoyé depuis la mise en service ; il n'était affiché nulle part jusqu'au 20/08/2026, où il est devenu le classement entre deux questions (voir [[Client-front]]). Aucune évolution de protocole n'a été nécessaire — c'était un manque d'affichage.

De même, `player_answered` ne dit **que** qui a répondu — la réponse elle-même reste serveur jusqu'au reveal.

## Messages client → serveur

| Type | Qui | Effet |
| --- | --- | --- |
| `auth` | tous | premier message obligatoire |
| `ready` | tous | bascule le témoin « prêt » (lobby uniquement) |
| `update_settings` | **hôte** | `questionCount`, `timePerQuestion`, `quizId`, `randomMix`, `survival`, `categories`, `jokers` |
| `start` | **hôte** | lance la partie |
| `answer` | tous | `questionIndex` + `answerIndex` (0–3) |
| `joker` | tous | `kind` (`fifty` \| `double` \| `scramble`) + `targetId` pour le brouillage |
| `play_again` | **hôte** | repasse le salon en lobby, nouvelle ligne `games` |
| `leave` | tous | fermeture 4002 |

**Toute restriction « hôte seulement » est revérifiée serveur** (`user_id != self.host_id` → `error not_host`). Le fait que le bouton soit caché côté client ne compte pas.

Les valeurs de réglage sont validées contre des listes blanches : `questionCount` dans `config.QUESTION_COUNT_CHOICES` (5/10/15/20), `timePerQuestion` dans `config.TIME_CHOICES` (15/30/60), `categories` filtré sur `config.CATEGORIES` (liste vide ou invalide → `None`, soit « tous les thèmes »).

## Erreurs applicatives courantes

`not_host`, `already_started`, `too_late`, `invalid_answer`, `already_answered`, `eliminated`, `no_quiz`, `no_questions`, `quiz_not_found`, `invalid_token`, `room_not_found`.

## Départ et transfert d'hôte

Une déconnexion **dans le lobby** retire le joueur ; si c'était l'hôte, le rôle passe au joueur présent depuis le plus longtemps (`min` sur `joined_at`). Une déconnexion **en cours de partie** garde le joueur dans le salon (marqué `connected: false`) : ses points restent acquis et il peut revenir. Elle déclenche aussi une réévaluation du « tout le monde a répondu », sans quoi la question attendrait un absent jusqu'au timeout.
