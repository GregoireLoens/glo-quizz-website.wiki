# Client (front)

React 19 + Vite + TypeScript strict + Tailwind v4 + Zustand. `client/src/`.

## Routes — `App.tsx`

| Route | Page | Auth |
| --- | --- | --- |
| `/` | `HomePage` — catalogue, recherche, filtres, Mix aléatoire | non |
| `/register` → `/register/code` | inscription puis **affichage unique du code** | non |
| `/login` | connexion pseudo + code | non |
| `/leaderboard` | classement Elo, onglets semaine / mois / toujours | non |
| `/join` | rejoindre par code | oui |
| `/game/:code` | **toute la partie** | oui |

Tout chemin inconnu redirige sur `/`.

> **`/game/:code` est une route unique** qui rend `LobbyView`, `PlayingView` ou `ResultsView` selon la `phase` poussée par le serveur. Ne pas introduire de navigation entre ces états : la phase vient du serveur, elle n'est pas une affaire d'URL — et une reconnexion doit retomber sur le bon écran sans redirection.

Il n'existe **ni page « Mes quiz » ni éditeur** : retirés le 06/08/2026, côté site comme côté API.

## Stores Zustand

| Store | Rôle |
| --- | --- |
| `authStore` | session persistée en localStorage sous la clé **`midi-quizz-auth`** (format zustand persist) |
| `gameStore` | miroir client de l'état de partie |
| `leadersStore` | top 3 général, pour les médailles affichées sur les avatars de tout le site |

### `gameStore.apply(msg)` — la seule porte d'entrée

Le store se met à jour **exclusivement** par `apply()`, un `switch` sur le type de message, façon reducer. `lib/ws.ts` ne fait qu'y déverser ce qui arrive. Écrire l'état depuis un composant, c'est se garantir une divergence avec le serveur au premier cas limite.

Détail utile : `questionStartedAt` est reconstitué à la reconnexion à partir de l'`elapsed` envoyé par le serveur (`Date.now() - elapsed * 1000`), ce qui resynchronise le timer d'affichage sans lui donner la moindre autorité.

## Client WebSocket — `lib/ws.ts`

Singleton `gameSocket`. Reconnexion automatique en backoff 500 ms → 5 s, sauf sur les codes fatals (4001, 4003, 4004, 4005). Un heartbeat serveur `ping` toutes les 10 s réarme le watchdog ; **25 s sans aucun message** forcent la fermeture puis la reconnexion, ce qui récupère le snapshot `joined` même si le navigateur n'a jamais reçu `onclose`. Le code 4000 (socket remplacée par un autre onglet) n'entraîne pas de reprise automatique — elle créerait une boucle — mais un écran explicite permet de **Reprendre la main**. Le token est envoyé en **premier message**, jamais dans l'URL. Voir [[Protocole-WebSocket]].

## Client REST — `lib/api.ts`

`api.get` et `api.post` uniquement — l'API n'expose plus ni PUT ni DELETE. Le token est injecté depuis `authStore` ; un `401` sur autre chose que le login déclenche un `logout()` automatique. Les erreurs lèvent une `ApiError` portant `status` et `code`.

## Design system

`front/Quizz Material 3.dc.html` est la **maquette de référence** : on ne la modifie pas. Les tokens réels sont déclarés dans `client/src/index.css` (`@theme` Tailwind v4) — **les réutiliser, jamais de couleur en dur**.

| Token | Valeur | Usage |
| --- | --- | --- |
| `--color-ink` | `#14120d` | fond de page |
| `--color-ink-2` | `#1c1913` | puits : champs, segmented, tuiles de code |
| `--color-card` | `#262218` | cartes |
| `--color-card-2` | `#302b1f` | survol de carte |
| `--color-line` / `--color-line-strong` | crème à 8 % / 16 % | filet de carte / bordure de contrôle |
| `--color-cream` | `#f7f5ee` | texte principal |
| `--color-cream-soft` | `#d6d1c1` | texte secondaire |
| `--color-muted` · `-soft` · `-deep` | `#a29c8b` · `#948e7f` · `#7e7868` | trois gris mesurés — `muted-deep` (3,6:1) est réservé aux placeholders et au chrome, **jamais à une information** |
| `--color-citron` · `--color-violet` · `--color-coral` | `#c9f45e` · `#aa9cff` · `#ff5f41` | les trois accents |
| `--color-gold` · `silver` · `bronze` | | podium et anneaux de rang |
| `--color-av-*` | citron, jade, lagon, violet, rose, abricot | palette d'avatar, choisie par le joueur — **ni or, ni argent, ni bronze** |

Typo : **Fredoka** pour les titres (`font-display`), **Inter** pour l'UI (`font-sans`), auto-hébergées via `@fontsource` — ce qui a permis d'activer une CSP stricte. Huit marches de taille (`--text-xs` … `--text-4xl`), quatre rayons (`--radius-sm` … `--radius-xl`).

Règles de forme :

- **Pilules (`rounded-full`) réservées aux contrôles** ; les cartes utilisent les rayons 22–28 px.
- **Aucune ombre portée.** `shadow-*` est proscrit — la profondeur vient du contraste fond/carte et des halos flous (`GlowBackdrop`).

## Composants

`AnswerCard`, `Avatar`, `AvatarPicker`, `BottomNav`, `Button`, `Card`, `Chip`, `EloDelta`, `Field`, `GlowBackdrop`, `Icon`, `KeyHint`, `LeaderboardRow`, `NavBar`, `PlayerBubble`, `Podium`, `ProgressBar`, `QuizCard`, `SegmentedControl`, `SettingRow`, `SurvivalBadge`, `Timer`.

## Avatar — la marque du joueur

Depuis le 06/08/2026, `Avatar` est la **source unique** de la marque d'un joueur : nav, salon, partie, ligne de classement, podium et carte quiz montaient jusque-là chacun leur propre pastille d'initiales, avec sa propre couleur tirée d'un hachage du pseudo.

Trois axes, dont deux seulement se choisissent :

- **`color`** — six teintes de luminosité voisine (`citron, jade, lagon, violet, rose, abricot`), pour qu'aucune ne crie plus fort qu'une autre dans une liste de vingt.
- **`symbol`** — une icône du jeu maison (`trophee, vie, serie, minuteur, jouer, clavier`) à la place des initiales, ou `null`.
- **`rank`** — **se gagne** : 1, 2 ou 3 posent l'anneau d'or, d'argent ou de bronze sur le disque, et la **couronne de laurier** de la même couleur autour. Ces trois couleurs sont volontairement absentes de la palette d'avatar : un anneau doré ne peut vouloir dire qu'une chose.

**Les lauriers se dessinent à toutes les tailles** — arbitrage de glo, contre la règle du design system, qui les coupait sous 44 px. Voir [[Decisions]]. La pastille pleine (`solid`) reste réservée au joueur connecté dans sa propre barre de navigation.

La couronne déborde de **25 % du diamètre de chaque côté** : c'est la place que doivent réserver les conteneurs, et elle a été prise partout où l'avatar en porte une —

| Surface | Taille | Place faite |
| --- | --- | --- |
| `NavBar` | 28 px (32 avant) | pilule montée à `h-12`, `pl-3` — la couronne ne devait pas croiser la bordure |
| `QuizCard` | 28 px | pied de carte en `gap-4 pt-5` : la couronne passait sur le filet |
| `LeaderboardRow` | 38 px | ligne en `gap-6 px-3 py-4` |
| `PlayingView` | 44 px | bandeau en `gap-6` — 22 px entre deux avatars, sinon les couronnes se chevauchent |
| `PlayerBubble` (salon) | 76 px | rien à faire : la bulle mesure déjà `size + 40` |
| `Podium` | 84 · 68 · 62 px | rien à faire |

`wreath={false}` existe toujours pour couper la couronne, mais plus aucun appel ne s'en sert.

### L'Elo de tout le monde en fin de partie (20/08/2026)

`Podium` accepte un slot facultatif `elo: { rating, delta } | null` par joueur, rendu sous les points :
le rating d'après-partie en `text-muted-soft`, puis une pastille `EloDelta`. Une marche qui porte l'Elo
**s'allonge** (206 / 156 / 120 px au lieu de 172 / 130 / 100) pour que le chiffre de rang garde sa place
— la colonne ne fait que 110 px sur mobile, l'information s'empile, elle ne s'aligne pas.

`EloDelta` gagne deux axes : la taille `sm` (`h-6`, 13 px) et `unit={false}`, qui coupe le suffixe
« Elo » de la pastille. Sur le podium la ligne juste au-dessus dit déjà « 1 024 Elo » ; répéter l'unité
dans la pastille en ferait un doublon dans 110 px de large. Partout ailleurs (`md`, `lg`) l'unité reste.

Le reste du classement passe par `LeaderboardRow` sans changement de contrat : l'Elo s'ajoute à la
`meta` fournie par l'appelant, la pastille de delta était déjà là.

### Écrans étroits : ce qui a été repris le 20/08/2026

Trois défauts mesurés au navigateur à 390, 360 et 320 px, tous corrigés dans la même passe.

**`LeaderboardRow` s'effondrait sous ~500 px.** Le budget réel à 390 px : 318 px de contenu, moins la
pastille de rang (30), l'avatar (38), la colonne de valeur (74) et quatre `gap-6` (96) — il restait
**80 px** pour le pseudo, la ligne secondaire *et* la pastille de delta, qui en occupe déjà 62. Le nom
cassait en plein milieu. Sous `sm`, la valeur et le delta descendent donc sous le nom, et l'écart tombe
à `gap-4` : 16 px suffisent au débordement de 9,5 px de la couronne de laurier.

**Le bloc « code du salon » sortait de l'écran.** Aligné à droite sur une seule ligne non sécable, il
s'étendait jusqu'à `right: 454px` sur un écran de 390 — soit 64 px hors champ, et 134 px à 320 px de
large. Le `scrollWidth` restant égal à la fenêtre, le contenu n'était même pas atteignable au scroll :
**le bouton « Partager » d'un salon multijoueur n'existait pas sur téléphone.** Le bloc prend désormais
toute la largeur sous `sm`, ses actions passent à la ligne, et le code descend à 32 px.

**La nav basse ne recouvre rien** : `index.css` réserve déjà la hauteur correspondante sous `md`
(vérifié — le pied de l'accueil s'arrête à 771,5 px pour une nav qui commence à 772).

### Raccourcis clavier en partie (20/08/2026)

`KeyHint` était livré par le design system et n'était importé nulle part ; il n'existait aucun
`keydown` dans le front. `PlayingView` écoute désormais : **A–D choisit une réponse, Entrée la valide.**

- Les lettres passent par `event.key`, les chiffres 1–4 par `event.code` — sur un clavier français,
  `key` ne rend un « 1 » qu'avec Shift, alors que `Digit1` est indépendant de la disposition.
- L'écouteur relit l'état via `getState()`, comme la validation automatique : il n'est branché qu'une
  fois et ne se rebranche pas à chaque sélection.
- Il rend la main dès qu'une saisie a le focus (`INPUT`, `TEXTAREA`, `SELECT`, `contentEditable`) ou
  qu'un modificateur est enfoncé, et ne fait rien hors phase `question`, une fois la réponse verrouillée,
  ou pour un joueur éliminé en Survie.
- Les badges ne s'affichent qu'à partir de `lg` : ils n'ont aucun sens sur un écran tactile.

**Un seul chemin d'envoi.** Bouton « Valider », touche Entrée et validation automatique passent tous
par le même `submit()`, gardé par un `useRef` qui retient le `questionStartedAt` déjà envoyé. Sans ça,
cliquer le bouton puis appuyer sur Entrée envoyait deux fois : `locked` n'arrive qu'avec l'`answer_ack`
du serveur, et le navigateur active de son côté le bouton qui a le focus. Le serveur refusait bien le
doublon (`already_answered`), mais mieux vaut ne pas l'émettre. Le repère est l'horodatage et non
l'index, pour qu'un `play_again` reparte à l'index 0 sans buter sur un index déjà marqué.

### `/me` — profil et historique (20/08/2026)

Route sous `RequireAuth`, atteinte depuis « Mon profil » dans le menu du profil de la nav. Elle
n'est pas une des trois sections de la nav basse, qui reste malgré tout affichée : la masquer
enfermerait le joueur sur un écran sans autre sortie que le logo.

`EloSparkline` est le seul graphique du site. Série unique, donc **pas de légende** — le titre de la
carte nomme la donnée. Trait de 2 px en citron, rating de départ en filet discret, et une bande de
survol par point qui porte son `<title>`. Les valeurs sont écrites avec les jetons de texte (`cream`,
`muted-deep`), **jamais en citron** : la couleur porte la ligne, pas les chiffres. L'historique juste
en dessous tient lieu de vue tabulaire, et la courbe n'apparaît qu'à partir de deux parties classées —
une droite entre deux points n'apprend rien que la pastille de delta ne dise déjà.

Deux choix imposés par les écrans étroits, après une première version illisible à 390 px :

- **Les étiquettes sont en HTML, pas dans le SVG.** Dedans, elles étaient mises à l'échelle avec le
  tracé et devenaient minuscules sur téléphone.
- **Le SVG ne porte que la géométrie**, étirée librement (`preserveAspectRatio="none"`, viewBox
  `0 0 100 100`) avec un trait qui, lui, ne s'étire pas (`vectorEffect="non-scaling-stroke"` — il
  conserve aussi le pas des tirets). Le repère de fin est un élément HTML positionné : un `<circle>`
  serait devenu une ellipse sous cet étirement.

Les rangs s'écrivent avec `formatRank` (`1er`, puis `2e`, `3e`…) — pas de féminin, un rang qualifie
toujours une place, jamais une personne.

### Les jokers (20/08/2026)

`lib/jokers.ts` est la **source unique** : libellé long et court, emoji, effet en une ligne, détail,
risque et jeton de couleur. La barre de jeu, l'infobulle et la page de règles lisent tous ce tableau,
donc un libellé ne peut pas diverger d'un écran à l'autre.

- **`JokerBar`** — quatre pilules de 44 px de haut. Un joker dépensé reste affiché, éteint : savoir ce
  qu'on a déjà brûlé fait partie de la lecture de la partie. Sous `sm`, les libellés passent au format
  court (`short`) pour que les **quatre** boutons tiennent sur une seule ligne à 390 px —
  mesuré à 79 + 85 + 61 + 74 px, écarts compris. Sur deux lignes, le dernier joker tombait pile
  sous la nav basse au premier affichage. **Avec un seul adversaire visable, le sélecteur de cible
  ne s'ouvre pas** : un clic suffit.
- **`locked` est distinct de `disabled`.** Une réponse validée coupe le moitié-moitié et le pari, qui
  ne changeraient plus rien — mais **pas le braquage**, qui se résout au décompte. L'interface les
  coupait tous les trois, en contradiction avec la règle serveur.
- **`Tooltip`** — absent du design system, il en reprend les fondations (surface `ink`, filet `line`,
  aucune ombre). **Piloté par un état React, pas par `group-hover`** : deux utilitaires de `display`
  qui s'opposent se départagent à l'ordre du CSS généré, ce qui avait déjà fait apparaître les deux
  logos de la nav en même temps. L'infobulle ne porte jamais une information indispensable — le survol
  n'existe pas au tactile, le détail vit sur `/jokers`.
- **Réponses écartées** — la carte reste en place, vidée (« — écartée — »), plutôt que retirée : un
  trou dans la grille déplacerait les autres réponses en pleine lecture.
- **Les annonces de joker ont un emplacement réservé** (21/08/2026). Le bandeau « X joue tel joker »
  était inséré dans le flux au-dessus du minuteur : tout l'écran sautait de 50 px pile quand quelqu'un
  jouait — en pleine lecture de la question. La fente de 36 px existe désormais dès le début de la
  question, vide, et se remplit sans rien déplacer ; elle porte aussi les refus de joker (prioritaires,
  cliquables), qui décalaient la barre et le bouton « Valider ». Même logique pour le moitié-moitié :
  une carte écartée garde son texte d'origine **invisible** sous le « — écartée — », sans quoi une
  réponse sur deux lignes rétrécirait la carte et ferait bouger la grille. Stabilité vérifiée au
  pixel (question, cartes, « Valider ») chez le joueur et chez l'adversaire, pour un joker joué, un
  moitié-moitié et un refus.
- **Annonce du braquage au reveal** des deux côtés : sans un mot à l'écran, une bonne réponse qui
  change de camp au décompte serait incompréhensible.
- **Les refus de joker s'affichent** (20/08/2026). `errorMsg` n'était rendu que dans `LobbyView` : un
  joker refusé en pleine partie ne disait **rien**, le clic restait sans effet et le joker paraissait
  cassé. Le bandeau précise que le joker n'a pas été dépensé.

- **Le bouclier ne s'affiche pas comme les autres.** Rien ne part à la table quand il est joué ;
  son porteur seul reçoit son `joker_used` et sa liste de joueurs à jour. Côté rendu, `shieldActive`
  allume l'anneau « engagé » sur son bouton, et le reveal l'annonce des deux côtés : « Bouclier tenu
  — tu encaisses le braquage de X » chez le porteur, « Braquage bloqué — X avait posé son bouclier,
  et tu y laisses ton joker » chez l'assaillant. `--color-silver` lui sert de ton : métallique,
  défensif, et déjà un jeton du système.

> **Le brouillage a été remplacé par le braquage le 20/08/2026.** Il agissait sur l'écran de la cible,
> donc il fallait le poser avant qu'elle réponde — en duel, injouable. Tout son appareillage client a
> disparu avec lui : mélange mémorisé de l'ordre des réponses, lettres masquées, bandeau, minuteur
> d'expiration et neutralisation des raccourcis clavier. `PlayingView` y a perdu deux hooks.

`/jokers` est une page **publique et indexable** : c'est du contenu de jeu, pas du compte. Elle
s'ouvre dans un onglet à part (`target="_blank"`, `rel="noopener noreferrer"`) depuis le salon, pour
qu'on puisse lire les règles sans quitter une partie en cours.

### Le classement entre les questions (20/08/2026)

`RoundStandings` s'affiche pendant le reveal, **à la place de la barre de jokers** : elle n'a plus
d'usage une fois la réponse tombée, et c'est le moment où l'on lit sa position — donc où l'on décide
s'il faudra dépenser un joker à la question suivante. Sans lui, le système de jokers se jouait à
l'aveugle.

Le serveur envoyait ce classement dans **chaque** `reveal` depuis la mise en service ; rien ne le
lisait. Il n'y a donc eu aucune évolution de protocole, et rien n'est recalculé côté client : l'ordre
vient de `_rank_key`, bonnes réponses d'abord.

Les places gagnées ou perdues viennent de `previousRanking`, dans le store. **Il se remplit à
l'arrivée du message `question`, pas à celle du `reveal`** : le cas `question` vide `reveal`, si bien
qu'au reveal suivant il n'y aurait plus rien à sauvegarder — c'est exactement le bug qui a fait
afficher zéro flèche sur une partie entière, alors que les rangs bougeaient à l'écran. Une
reconnexion repart sans historique : pas de flèches au premier reveal qui suit, plutôt qu'un
mouvement inventé.

Au-delà de cinq joueurs la liste est coupée, mais **la ligne du joueur est toujours conservée** : sa
propre position est la seule qui serve à décider. Un saut de rang entre deux lignes non contiguës
est marqué par une respiration verticale.

La carte d'accueil ne dit plus « 0 partie » : le compteur n'apparaît qu'une fois la première partie
jouée, un zéro sur chaque carte d'un catalogue neuf n'informant de rien.

D'où vient le `rank` : du classement de la liste affichée (podium, fin de partie) ou, hors classement, du top 3 général de `leadersStore` — c'est ce qui met une couronne sur le meilleur joueur jusque dans un salon.

> **Les tokens `--color-av-*` vivent dans un bloc `@theme static` à part.** Ils ne sont jamais employés par une classe utilitaire — la couleur d'un joueur se lit à l'exécution, en `var()` dans un style inline — et Tailwind v4 n'émet que les variables de `@theme` qu'il voit utilisées. Sans `static`, elles disparaissent de la feuille compilée et **tous les avatars sortent transparents** (constaté à l'implémentation).

### Où le joueur choisit

`AvatarPicker` (couleur + symbole + aperçu) est monté à deux endroits, et deux seulement :

1. **Étape 2 de l'inscription** (`/register`), après le pseudo et **avant** l'affichage du code unique. Le compte est créé dès l'étape 1 — un « pseudo déjà pris » ne doit jamais tomber après un choix de couleur — et l'étape se saute (« Plus tard »).
2. **Panneau « Mon avatar »** du menu de profil de la `NavBar`, à tout moment.

Les deux enregistrent par `POST /api/auth/avatar` et rafraîchissent `authStore.setUser`. `App.tsx` resynchronise aussi le profil persisté depuis `/api/auth/me` au chargement : une session localStorage d'avant l'avatar récupère ainsi sa couleur.

## Mobile

Sous 768 px, les liens de la barre haute cèdent la place à `BottomNav`, fixe en bas, **trois entrées** (Explorer, Multijoueur, Classement), « Multijoueur » occupant la place centrale surélevée. `index.css` réserve les 72 px correspondants en `padding-bottom` du body, pour que le bas des pages ne passe jamais sous la barre. Tout le site est vérifié de 320 à 390 px, sans débordement horizontal.

## Répondre : deux clics

Dans `PlayingView`, **cliquer une carte ne fait que sélectionner** ; seul « Valider → » envoie la réponse au serveur. C'est le piège n° 1 des tests E2E : un script qui ne clique que les cartes n'envoie rien, toutes les questions partent au timeout et les scores restent à zéro.
