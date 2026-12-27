# Recettes optimisées

Arguments d'outils prêts à adapter. Remplace les valeurs entre chevrons et n'ajoute que les champs utiles. Les exemples `rows`, `sql` et `view` respectent l'enveloppe `data` du serveur Notion.

## 1. Trouver, puis lire seulement les pages retenues

```json
{
  "query": "lancement Q4",
  "filters": { "created_by_user_ids": ["me"] },
  "sort": "last_edited"
}
```

Pour une personne, sans filtres de contenu :

```json
{ "query": "Marie Dupont", "query_type": "user" }
```

Lis ensuite les 2 ou 3 pages les plus pertinentes, pas tous les résultats :

```json
{ "id": "https://www.notion.so/<page-id>" }
```

## 2. Lire des lignes sans rapatrier toute la base

```json
{
  "data": {
    "mode": "rows",
    "data_source_url": "collection://<uuid>",
    "filter": {
      "type": "group",
      "operator": "and",
      "filters": [
        { "type": "property", "property": "Statut", "propertyType": "select", "operator": "enum_is", "value": { "type": "exact", "value": "En cours" } }
      ]
    },
    "sort": [{ "property": "Priorité", "direction": "descending" }],
    "limit": 20,
    "filter_properties": ["Nom", "Statut", "Priorité"]
  }
}
```

Si la réponse contient `next_cursor`, renvoie-la comme `start_cursor` avec la même source, le même filtre et le même tri. Pour n'obtenir que les colonnes visibles d'une vue sauvegardée : `filter_properties: "visible"`.

## 3. Agréger ou joindre avec SQL

```json
{
  "data": {
    "mode": "sql",
    "data_source_urls": ["collection://<uuid>"],
    "query": "SELECT Statut, COUNT(*) AS total FROM [collection://<uuid>] WHERE Priorité = ? GROUP BY Statut LIMIT 20",
    "params": ["Haute"]
  }
}
```

Utilise SQL pour compter, joindre ou agréger. Pour lire ou réécrire du texte riche (mentions, liens, formatage), préfère `rows` ou `view`.

## 4. Lire une vue sauvegardée

```json
{
  "data": {
    "mode": "view",
    "view_url": "https://www.notion.so/<db-id>?v=<view-id>",
    "archive_status": "active",
    "filter_properties": "visible"
  }
}
```

## 5. Chercher des notes de réunion par période

```json
{
  "filter": {
    "operator": "and",
    "filters": [
      { "property": "title", "filter": { "operator": "string_contains", "value": { "type": "exact", "value": "design" } } },
      { "property": "created_time", "filter": { "operator": "date_is_within", "value": { "type": "relative", "value": "the_past_week" } } }
    ]
  },
  "limit": 20
}
```

Somme maximale : 50 résultats, sans pagination. Une phrase comme « mes réunions récentes » est un filtre de date, pas un filtre de titre.

## 6. Obtenir le contexte de la tâche

Appelle `notion-get-context` une fois avec l'intention et quelques mots-clés Notion. Exploite tout de suite les instructions, la mémoire et les `related_pages` renvoyés ; ne lis que les pages utiles. S'il renvoie `context_task`, continue le travail, puis appelle `notion-get-async-task` avec l'ID de la tâche avant de conclure ; chaque appel peut attendre jusqu'à 40 secondes et il faut répéter tant que la tâche tourne.

## 7. Mémoire personnelle

Pour une préférence ou une décision précise :

```json
{ "query": "format préféré des comptes rendus", "limit": 10 }
```

`notion-memory-search` renvoie les meilleurs résultats, pas toute la base. Pour lister ou auditer les souvenirs : `notion-fetch` avec `id: "memory"` pour obtenir la page About et la source de souvenirs, puis `notion-query-data-sources` sur cette source.

## 8. Savoir ce qui a changé

Utilise d'abord `notion-get-version-changes` sur la page ou la base, avec la période la plus courte qui répond à la question (24 h par défaut). N'appelle `notion-view-version` que si le diff ne suffit pas, et à une date précise.

## 9. Fichiers et commentaires

- Un `notion-fetch` de page expose les fichiers sous forme de références `notion-file-block://...`. Appelle `notion-get-file-content` seulement si tu dois lire le contenu ; `notion-get-file-download-urls` seulement si tu dois partager un lien.
- Un seul `notion-get-comments` par page cible. Lis `suggested_edits_status` avant d'affirmer qu'il n'y a pas de suggestion ; utilise `notion-get-suggested-edit` pour une suggestion précise.
