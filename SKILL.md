---
name: notion-query-optimizer
description: À utiliser dès qu'une tâche recherche, lit ou interroge Notion (pages, bases de données, vues, notes de réunion, mémoire, commentaires, historique, fichiers), ou avant d'y écrire pour relire le strict nécessaire. Optimise les requêtes Notion pour économiser appels, latence, contexte et tokens.
---

# Optimiser les requêtes Notion

Objectif : obtenir la bonne information avec le minimum d'appels et de contexte, sans sacrifier la fiabilité. Ce skill complète les instructions et les schémas du serveur Notion ; il ne les remplace pas.

## Avant le premier appel

1. **ID ou URL connu ?** Va directement à l'outil de lecture adapté (`notion-fetch`, `notion-query-data-sources`). Ne recherche pas.
2. **Quel est le strict minimum ?** Un titre et un ID suffisent souvent. Pour une base, seulement les propriétés utiles ; pour un historique, seulement la période demandée.
3. **Quel scope l'utilisateur a-t-il donné ?** Page, base, vue, personne, date, équipe. Utilise-le comme filtre au lieu d'élargir.
4. **La question est-elle claire ?** Si tu ne peux pas formuler ce qui manque, demande un lien ou une précision avant de balayer tout l'espace.

## Charger seulement ce qui sert (DSH)

Les outils Notion se chargent à la demande. Charge un petit lot avec `mcp__notion__load_tools` au moment du besoin, puis réutilise-le. Ne charge pas tout le catalogue : chaque définition chargée reste dans le contexte de l'agent.

- Lire et identifier : `notion-search`, `notion-fetch`, `notion-get-context`.
- Bases et vues : `notion-query-data-sources` ; ajoute `notion-fetch` pour le schéma d'une source (`collection://...`) ou d'une vue (`view://...`).
- Selon le besoin : `notion-query-meeting-notes`, `notion-memory-search`, `notion-get-comments`, `notion-get-version-changes` / `notion-view-version`, `notion-get-file-content` / `notion-get-file-download-urls`, `notion-get-users` / `notion-get-teams` / `notion-get-groups`.
- Charge `notion-get-tool-access` seulement si une limite de plan est signalée ou si l'utilisateur s'informe de ses accès.

## Ordre de lecture

1. **Contexte** : appelle `notion-get-context` une seule fois lorsque la tâche dépend d'instructions, de specs, de décisions ou de projets documentés dans Notion. Place-le en parallèle des lectures directes. En cas de `context_task`, continue à travailler puis vérifie la tâche avec `notion-get-async-task` avant la réponse finale. Ce n'est pas nécessaire pour une lecture déjà identifiée.
2. **Recherche** : `notion-search` seulement sans ID. Utilise des termes courts et spécifiques, des filtres et, pour une personne, `query_type: "user"`. Les résultats sont des pistes : lis les pages importantes avant de t'appuyer dessus. Pour les sources connectées, utilise `notion-connector-search` s'il est disponible.
3. **Lecture** : `notion-fetch` sur les seules pages retenues. Si la réponse indique `truncated`, ne relis pas toute la page : récupère seulement les sous-arbres utiles via `unknown_block_ids`.
4. **Spécialisé** : notes de réunion, backlinks, historique, commentaires, fichiers, mémoire, utilisateurs/équipes. Prends l'outil spécialisé avant une recherche générique.
5. **Bases et vues** : `notion-query-data-sources` avec le mode le plus précis. Ses paramètres vont dans une enveloppe `data`.
   - `mode: "view"` + `view_url` : reproduit les filtres et tris de la vue ; utilise `filter_properties: "visible"` pour limiter les colonnes.
   - `mode: "rows"` + `data_source_url` : valeurs fidèles (texte riche, liens, mentions). Filtre et trie côté outil, borne avec `limit` (max 100) et `filter_properties`. Pagine avec `next_cursor` → `start_cursor` seulement si nécessaire.
   - `mode: "sql"` + `data_source_urls` : joints ou agrégats uniquement. Sélectionne les colonnes utiles, filtre et utilise `LIMIT`. La sortie SQL peut omettre mentions, liens et formatage : ne t'en sers pas pour réécrire du texte riche.
   - Pour les formes exactes, lis `notion://docs/query-data-sources` et `notion://docs/query-data-sources-filter-schema` seulement si le schéma de l'outil ne suffit pas.

## Éviter les appels inutiles

- Parallélise seulement les lectures indépendantes, par petits lots. En cas de `rate_limited`, réduis le parallélisme et respecte `retry_after_seconds`.
- Réutilise les IDs, URLs, `data_source_url` et noms de propriétés déjà obtenus ; ne relance pas la même recherche.
- Après un résultat vide, reformule ou élargis une seule fois, puis demande un lien ou une précision.
- Ne relis pas une page après une écriture acceptée. Pour une écriture volumineuse, utilise `allow_async` sans polling serré.
- Une recherche qui renvoie `notices` a ignoré des filtres : ne la rejoue pas à l'identique, adapte la stratégie.
- Résume avec titre et lien ; signale les troncatures et les omissions.

## Références

- `references/tool-cheatsheet.md` : paramètres, limites et pièges par outil, accès et quotas.
- `references/recipes.md` : exemples JSON pour search, rows, SQL, view, notes de réunion et mémoire.
- Ressources MCP à lire seulement au besoin : `notion://docs/query-data-sources`, `notion://docs/query-data-sources-filter-schema`, `notion://docs/query-meeting-notes-filter-schema`, `notion://docs/memory`, `notion://docs/workflows`.
