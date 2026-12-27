# notion-query-optimizer

Skill [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) pour interroger Notion avec le moins d'appels et de contexte possible.

## Ce que fait le skill

- charge uniquement les outils Notion nécessaires, par lots, avec `mcp__notion__load_tools` ;
- va directement à `notion-fetch` ou `notion-query-data-sources` quand l'ID ou l'URL est connu ;
- utilise `notion-get-context` à bon escient, puis les recherches et outils spécialisés ;
- borne les lectures de bases : modes `rows`/`sql`/`view`, `limit`, `filter_properties`, filtres et pagination ;
- évite les relectures, les recherches identiques, le polling serré et les vérifications inutiles ;
- documente les limites de débit, quotas, résultats tronqués et tâches asynchrones.

## Contenu

- `SKILL.md` : instructions principales.
- `references/tool-cheatsheet.md` : paramètres, limites et pièges par outil.
- `references/recipes.md` : exemples JSON pour les principales requêtes.

## Prérequis

- DeepSeek Harness avec le plugin Notion (`@deepseek-ai/dsh-notion`) installé et connecté.
- Les outils Notion sont chargés à la demande par DSH ; ce dépôt ne fournit que les instructions du skill.

## Installation

### Globale (tous les workspaces)

```sh
git clone https://github.com/250366Cor/notion-query-optimizer.git "$HOME/.dsh/skills/notion-query-optimizer"
```

### Projet

Depuis la racine du workspace :

```sh
mkdir -p .dsh/skills
git clone https://github.com/250366Cor/notion-query-optimizer.git .dsh/skills/notion-query-optimizer
```

### Mise à jour

```sh
git -C "$HOME/.dsh/skills/notion-query-optimizer" pull
```

Le dossier projet (`.dsh/skills`) est prioritaire sur le dossier global (`~/.dsh/skills`) quand les deux contiennent un skill de même nom.

## Utilisation

Demandez simplement une action Notion en langage naturel. Le skill est sélectionné automatiquement grâce à sa description ; il n'est pas nécessaire de nommer l'outil ou le skill.

```text
/notion-query-optimizer
```

Cette forme explicite sert à forcer le chargement. Dans une session DSH déjà ouverte, rechargez la page du GUI ou ouvrez une nouvelle conversation après l'ajout ou la modification d'un `SKILL.md` : le menu `/` met sa liste en cache par conversation.

## Sources

Les recommandations reprennent les contrats du serveur Notion MCP, complétés par la documentation officielle :

- [Recherche et lecture Notion MCP](https://developers.notion.com/guides/mcp/tools-search-reference)
- [Bases de données et vues Notion MCP](https://developers.notion.com/guides/mcp/tools-databases-reference)
- [Limites de débit Notion MCP](https://developers.notion.com/guides/mcp/rate-limits)
- [FAQ des outils Notion MCP](https://developers.notion.com/guides/mcp/tools-faqs)
- Ressources MCP `notion://docs/query-data-sources`, `notion://docs/query-data-sources-filter-schema`, `notion://docs/query-meeting-notes-filter-schema` et `notion://docs/memory`.

Les contrats des outils Notion peuvent évoluer. En cas de doute, consultez le schéma de l'outil ou la ressource MCP correspondante.

## Licence

MIT — voir [LICENSE](LICENSE).
