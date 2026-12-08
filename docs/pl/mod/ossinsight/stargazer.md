---
url: /pl/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

Pobierz dane gwiazdek repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | Wypisz gwiazdki repozytorium |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | Pobierz rozkład gwiazdek według krajów |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | Pobierz trend historii gwiazdek |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | Pobierz rozkład gwiazdek według organizacji |


### x ossinsight stargazer ls

Wypisz gwiazdki repozytorium


- **Przykłady**:

Pobierz listę gwiazdek repozytorium

```sh
x ossinsight stargazer ls <owner/repo>
```

Pobierz gwiazdki za 30 dni

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

Pobierz gwiazdki w formacie CSV

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

Pobierz gwiazdki w formacie JSON

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

Pobierz rozkład gwiazdek według krajów


- **Przykłady**:

Pobierz rozkład gwiazdek według krajów

```sh
x ossinsight stargazer countries <owner/repo>
```

Pobierz rozkład za 7 dni

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

Pobierz w formacie JSON

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

Pobierz trend historii gwiazdek


- **Przykłady**:

Pobierz historię gwiazdek

```sh
x ossinsight stargazer history <owner/repo>
```

Pobierz historię za 30 dni

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

Pobierz w formacie JSON

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

Pobierz rozkład gwiazdek według organizacji


- **Przykłady**:

Pobierz rozkład gwiazdek według organizacji

```sh
x ossinsight stargazer orgs <owner/repo>
```

Pobierz drugą stronę

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

Pobierz w formacie JSON

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight stargazer orgs
```