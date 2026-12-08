---
url: /pl/mod/ossinsight/collection.md
---
# x ossinsight collection

Pobierz dane kolekcji

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | Wypisz wszystkie kolekcje |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | Wypisz popularne kolekcje |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | Pobierz ranking repozytoriów kolekcji |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | Wypisz repozytoria kolekcji |


### x ossinsight collection ls

Wypisz wszystkie kolekcje


- **Przykłady**:

Wypisz wszystkie kolekcje (domyślna tabela interaktywna)

```sh
x ossinsight collection ls
```

Wypisz kolekcje w formacie CSV

```sh
x ossinsight collection ls --csv
```

Wypisz kolekcje w formacie TSV

```sh
x ossinsight collection ls --tsv
```

Wypisz kolekcje w formacie JSON

```sh
x ossinsight collection ls --json
```

Wypisz kolekcje w formacie YAML

```sh
x ossinsight collection ls --yml
```

- **Użycie**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

Wypisz popularne kolekcje


- **Przykłady**:

Wypisz popularne kolekcje (domyślna tabela interaktywna)

```sh
x ossinsight collection hot
```

Wypisz popularne kolekcje w formacie CSV

```sh
x ossinsight collection hot --csv
```

Wypisz popularne kolekcje w formacie JSON

```sh
x ossinsight collection hot --json
```

- **Użycie**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

Pobierz ranking repozytoriów kolekcji


- **Przykłady**:

Pobierz ranking kolekcji według gwiazdek

```sh
x ossinsight collection ranking <collection-id> --type stars
```

Pobierz ranking kolekcji według issues

```sh
x ossinsight collection ranking <collection-id> --type issues
```

Pobierz ranking kolekcji według PR

```sh
x ossinsight collection ranking <collection-id> --type prs
```

Pobierz ranking za okres 90 dni

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Użycie**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

Wypisz repozytoria kolekcji


- **Przykłady**:

Pobierz repozytoria kolekcji

```sh
x ossinsight collection repos <collection-id>
```

Pobierz drugą stronę repozytoriów

```sh
x ossinsight collection repos <collection-id> --page 2
```

50 elementów na stronę

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Użycie**:

```sh
x ossinsight collection repos
```