# Aide-mémoire — lectures Notion

À consulter quand tu hésites entre deux outils ou avant de régler des paramètres limitants. Les contrats exacts restent ceux des schémas d'outils et des ressources MCP du serveur Notion.

## Tableau des outils

| Besoin | Outil | Paramètres et limites utiles | Pièges |
|---|---|---|---|
| Trouver des pages ou bases | `notion-search` | Termes courts et spécifiques ; filtres (créateur/éditeur, date, emplacement, titre seul, statut) ; jusqu'à 50 résultats ; `query_type: "user"` pour une personne ; tri | Les filtres/tris avancés dépendent du plan ; `notices` signale des options ignorées ; ne cherche pas un ID déjà connu ; ne couvre pas les sources connectées |
| Lire une page, base, source ou vue | `notion-fetch` | URL ou ID ; `collection://...` pour le schéma d'une source ; `view://...` pour une vue ; `id: "memory"` pour la page About et la base de souvenirs ; `truncated` + `unknown_block_ids` | Une page peut être très longue ; pas d'URL signée pour les fichiers ; ne relis pas pour vérifier une écriture acceptée |
| Contexte d'une tâche | `notion-get-context` | Une seule fois ; intention de la tâche + mots-clés ; renvoie instructions, skills, mémoire et pages liées ; `context_task` asynchrone | Ne pas l'appeler pour un ID déjà connu ni à chaque étape ; vérifier la tâche avant la réponse finale |
| Lignes d'une source | `notion-query-data-sources` | Modes `rows`, `sql`, `view` ; `filter_properties` ; `limit` jusqu'à 100 en rows ; pagination | Paramètres dans `data` ; SQL peut omettre mentions, liens et formatage ; quotas selon le plan |
| Pages récentes, favoris, partagées, privées | `notion-list-pages` | `source` : `recent`, `favorites`, `shared`, `private` ; `limit` 1–200 (défaut 50) ; `cursor` | Reflète les vues, pas les éditions ; pour les éditions, utiliser `notion-search` |
| Pages qui mentionnent une page | `notion-list-page-backlinks` | `page_size` 1–100 (défaut 25) ; `types` ; `cursor` | Ne renvoie que titre, ID et URL ; peut se terminer sans curseur |
| Notes de réunion | `notion-query-meeting-notes` | Filtre par titre, participants, dates, créateur/éditeur ; jusqu'à 50 résultats ; pas de pagination | Nécessite Business avec Notion AI ; une expression de date doit être un filtre de date, pas un titre |
| Souvenirs et préférences | `notion-memory-search` | `query` jusqu'à 500 caractères ; `limit` défaut 10, max 50 | Renvoie les meilleurs résultats, pas tout ; pour lister ou auditer, lis `memory` puis interroge la source de souvenirs |
| Commentaires et suggestions | `notion-get-comments` | Tous les fils de la page ; `suggested_edits_status` indique si les suggestions sont incluses | Vérifie ce statut avant de conclure qu'il n'y a aucune suggestion |
| Historique et versions | `notion-get-version-changes`, `notion-view-version` | Plage par défaut 24 h ; version à une date ISO ; accès édition requis | Ne parcours pas tout l'historique sans période ; la profondeur dépend du plan |
| Fichiers | `notion-get-file-content`, `notion-get-file-download-urls` | `notion-file-block://` référence fichier ; liens de partage expirant | `get-file-content` peut être indisponible pour une connexion workspace-owned ; ne demande pas les deux par défaut |
| Personnes, équipes, groupes | `notion-get-users`, `notion-get-teams`, `notion-get-groups` | Recherche par nom ou email ; pagination | Évite de lister tout le monde ; pour une recherche d'utilisateur, `notion-search` avec `query_type: "user"` |
| Calendrier | `notion-calendar-list-events`, `notion-calendar-list-coworkers-events` | Plage de dates étroite ; calendriers ou contacts ciblés | Évite les plages larges ; une disponibilité n'est pas un contenu de page |
| Accès et plan | `notion-get-tool-access` | `tool_names` pour cibler | Pas un préflight systématique ; les outils appliquent déjà leurs restrictions |

## `notion-query-data-sources` en pratique

- Tous les paramètres sont dans l'objet `data`.
- **rows** : `data_source_url` (`collection://...`), `filter`, `sort`, `limit` (défaut 50, max 100), `filter_properties`, `start_cursor`. La réponse peut fournir `next_cursor` ; renvoie-le comme `start_cursor` avec les mêmes source, filtre et tri.
- **Filtres** : groupe `{"type":"group","operator":"and"|"or","filters":[...]}` ; deux niveaux de groupes au maximum. Utilise les noms exacts des propriétés et le champ `propertyType` attendu.
- **view** : `view_url` ; `filter_properties: "visible"` pour les colonnes visibles, ou une liste de noms/IDs ; `archive_status` : `active`, `archived` ou `all` (la corbeille reste exclue) ; pagination `start_cursor`.
- **sql** : `data_source_urls`, `query`, `params`. Requête SQLite en lecture seule ; noms de tables entre crochets ou guillemets ; valeurs avec `?` ; booléens `__YES__` et `__NO__` ; filtre et `LIMIT` dans la requête.
- Un filtre de propriété utilise `operator` et `value` typés (par exemple `enum_is` + `{"type":"exact","value":"En cours"}`). Le schéma complet est dans `notion://docs/query-data-sources-filter-schema`.
- **Quotas** : le mode `view` est disponible sur tous les plans. Le SQL multi-sources demande Business/Enterprise avec Notion AI ; les autres plans partagent une allocation horaire entre SQL mono-source et rows. Après `usage_limit_reached`, lis `retry_after_seconds` et change de mode ou attends.

## Accès, limites et charges

- Les filtres avancés de recherche (éditeur, date d'édition, plusieurs teamspaces, titre seul, statut) demandent Business/Enterprise avec le MCP complet. Si un filtre est ignoré, la réponse l'indique dans `notices`.
- Les notes de réunion demandent Business ou plus avec Notion AI.
- L'historique et la restauration de versions demandent un accès édition ; la profondeur dépend du plan.
- `notion-get-file-content` n'est pas disponible pour les connexions workspace-owned : utilise alors `notion-get-file-download-urls`.
- `notion-get-context` renvoie souvent un `context_task` ; chaque appel à `notion-get-async-task` peut attendre jusqu'à 40 secondes. Continue le travail pendant ce temps et ne fais pas de boucle serrée.
- `rate_limited` : lis `retry_after_seconds` et réduis les opérations parallèles. `usage_limit_reached` : attends le reset ou change de mode.
- En cas de `truncated`, récupère seulement les `unknown_block_ids` nécessaires ; un `object_not_found` peut signaler un problème de permissions plutôt qu'un échec temporaire.
