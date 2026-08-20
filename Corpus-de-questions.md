# Corpus de questions

Le catalogue est **en lecture seule** : plus aucun quiz n'entre par l'API. Les deux scripts d'import sont le seul chemin d'écriture dans `quizzes` et `questions`.

## État (base de dev, 20/08/2026)

| Propriétaire | Quiz | Questions | Provenance |
| --- | --- | --- | --- |
| **OpenQuizzDB** | 207 | 6 224 | corpus libre FR, CC BY-SA |
| **Midi Quizz** | 34 | 1 288 | contenu maison fourni par glo |

14 catégories. La chute par rapport au 06/08 (246 quiz / 7 393 questions côté OpenQuizzDB) vient du
retrait de la catégorie **People**, décidé le 20/08/2026 — voir plus bas.

Le **compte propriétaire porte l'attribution** : partout où l'auteur d'un quiz s'affiche, la provenance se lit. C'est la raison d'être de ces deux comptes distincts.

## Les deux importeurs

Même forme, mêmes garanties :

| | `import_openquizzdb.py` | `import_quiz_maison.py` |
| --- | --- | --- |
| Source | `server/openquizzdb/` (miroir GitHub Zeuh/OpenQuizzDB) | `server/quiz_maison/`, format OpenTDB `{"results": […]}` |
| Propriétaire | « OpenQuizzDB » | « Midi Quizz » |
| Clé du manifeste | id numérique OpenQuizzDB | `category` du JSON (« Grand thème : Sous-thème ») |
| Lancement | `python -m app.import_openquizzdb /app/openquizzdb` | `python -m app.import_quiz_maison /app/quiz_maison` |

```bash
docker compose exec server python -m app.import_openquizzdb /app/openquizzdb
docker compose exec server python -m app.import_quiz_maison /app/quiz_maison
```

**Jamais au démarrage** : ces scripts se lancent à la main, quand glo fournit du contenu.

## Le manifeste décide, pas le fichier source

Chaque importeur porte un `MANIFEST` en tête de fichier. C'est **lui** qui fixe la catégorie du site, le titre et l'emoji du quiz produit — le fichier source n'est jamais retouché. Ajouter du contenu, c'est donc ajouter une entrée au manifeste, pas éditer un JSON.

Deux clés sources qui pointent vers le même titre **fusionnent** dans un seul quiz : c'est ce qui permet de regrouper des séries qui n'ont qu'une poignée de questions chacune.

### `MERGE_INTO` (import maison)

`{titre: propriétaire}` — un titre du manifeste peut **compléter un quiz appartenant à l'autre corpus** au lieu d'en créer un doublon. Résolution par (titre, propriétaire), insertion des seuls énoncés absents, positions à la suite.

Cas réel : les questions Pokémon maison ont été ajoutées au quiz « Pokemon » d'OpenQuizzDB (décision glo du 04/08/2026). **Effet de bord assumé** : ces questions s'affichent sous l'auteur OpenQuizzDB, l'attribution visible n'est donc plus exacte pour elles. Pas de problème de licence — le CC BY-SA porte sur le corpus source, pas sur les ajouts.

## Garanties

- **Idempotence** par (propriétaire, titre) : un quiz déjà importé est ignoré, un `MERGE_INTO` ne réinsère pas un énoncé déjà présent. Rejouer un import est sans effet.
- **Mélange déterministe** des 4 réponses côté import maison : la graine est l'énoncé lui-même (`_shuffled`). Sans graine fixe, deux imports du même fichier produiraient des ordres différents, donc des bases divergentes.
- **Plafond dur de 50 questions par quiz** (`MAX_QUESTIONS_PER_QUIZ`). Une fusion qui dépasse **coupe les questions les plus difficiles** et le dit à l'écran — plus de troncature silencieuse depuis le 04/08/2026.
- Limites de format : titre 80, énoncé 300, réponse 120 caractères, exactement 4 réponses. Elles vivaient dans `schemas.QuizIn` tant que l'API acceptait des quiz ; depuis le retrait de la création, l'import est le seul endroit où elles s'appliquent.

## Ajouter du contenu

1. glo fournit un JSON (format OpenTDB pour le maison).
2. Le ranger dans `server/quiz_maison/`.
3. **Contrôler le fichier avant import** : doublons d'énoncés, longueurs, 4 réponses distinctes. C'est ce contrôle préalable qui a permis d'annoncer « 504/504 acceptées » sans surprise.
4. Ajouter les entrées au `MANIFEST` (catégorie, titre, emoji), en décidant des fusions.
5. Importer en dev, vérifier les chiffres, puis rejouer l'import pour confirmer l'idempotence.
6. En prod : **sauvegarder la base avant** (`VACUUM INTO`), importer, vérifier le catalogue.

Une catégorie qui n'existe pas dans `config.CATEGORIES` doit y être ajoutée d'abord — elle apparaît alors dans les filtres de l'accueil et dans la restriction de thèmes des modes Aléatoire et Survie.

## Retirer une catégorie

Sortir une catégorie de `config.CATEGORIES` ne suffit pas : les quiz restent en base et continuent
de sortir dans `GET /api/quizzes`, dans le Mix aléatoire et en Survie. Le retrait tient en trois gestes :

1. Retirer l'entrée de `config.CATEGORIES` — le filtre d'accueil et `_clean_categories()` (moteur de
   jeu) l'écartent aussitôt, y compris dans une sélection de thèmes enregistrée avant le retrait.
2. Retirer ses entrées du `MANIFEST` de l'importeur concerné, sans quoi le prochain import la
   ressuscite.
3. L'inscrire dans `db.RETIRED_CATEGORIES` : `_purge_retired_categories()` supprime ses quiz **à
   chaque démarrage** (voir [[Modele-de-donnees]]). C'est ce qui met une base déjà déployée à jour
   sans intervention manuelle sur le VPS.

Les questions partent en cascade ; les parties déjà jouées survivent avec un `quiz_id` à NULL, donc
sans perte d'historique ni d'Elo. **L'opération est irréversible côté base** — elle se rejoue en
remettant les entrées au manifeste et en relançant l'import, les JSON sources n'étant jamais touchés.

Fait une fois à ce jour : **People**, 39 quiz et 1 169 questions, le 20/08/2026 (décision glo).

## Licence et crédit

Le corpus OpenQuizzDB est sous **CC BY-SA** : le crédit est porté par le compte propriétaire, visible sur chaque quiz. À conserver en toute circonstance.
