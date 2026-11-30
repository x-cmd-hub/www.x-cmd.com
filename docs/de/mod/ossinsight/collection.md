---
url: /de/mod/ossinsight/collection.md
---
# x ossinsight collection

Collections-Daten abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | Alle Collections auflisten |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | Beliebte Collections auflisten |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | Repository-Ranking einer Collection abrufen |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | Repositorys einer Collection auflisten |


### x ossinsight collection ls

Alle Collections auflisten


- **Beispiele**:

Alle Collections auflisten (interaktive Standardtabelle)

```sh
x ossinsight collection ls
```

Collections im CSV-Format auflisten

```sh
x ossinsight collection ls --csv
```

Collections im TSV-Format auflisten

```sh
x ossinsight collection ls --tsv
```

Collections im JSON-Format auflisten

```sh
x ossinsight collection ls --json
```

Collections im YAML-Format auflisten

```sh
x ossinsight collection ls --yml
```

- **Verwendung**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

Beliebte Collections auflisten


- **Beispiele**:

Beliebte Collections auflisten (interaktive Standardtabelle)

```sh
x ossinsight collection hot
```

Beliebte Collections im CSV-Format auflisten

```sh
x ossinsight collection hot --csv
```

Beliebte Collections im JSON-Format auflisten

```sh
x ossinsight collection hot --json
```

- **Verwendung**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

Repository-Ranking einer Collection abrufen


- **Beispiele**:

Collection-Ranking nach Stargazern abrufen

```sh
x ossinsight collection ranking <collection-id> --type stars
```

Collection-Ranking nach Issues abrufen

```sh
x ossinsight collection ranking <collection-id> --type issues
```

Collection-Ranking nach PRs abrufen

```sh
x ossinsight collection ranking <collection-id> --type prs
```

Ranking für den Zeitraum 90 Tage abrufen

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Verwendung**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

Repositorys einer Collection auflisten


- **Beispiele**:

Repositorys einer Collection abrufen

```sh
x ossinsight collection repos <collection-id>
```

Zweite Seite der Repositorys abrufen

```sh
x ossinsight collection repos <collection-id> --page 2
```

50 Einträge pro Seite

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Verwendung**:

```sh
x ossinsight collection repos
```