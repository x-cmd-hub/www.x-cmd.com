---
url: /pl/mod/ossinsight/pr.md
---
# x ossinsight pr

Pobierz dane autorów PR repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | Wypisz autorów PR |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | Pobierz rozkład autorów PR według krajów |
| [x ossinsight pr history](#x-ossinsight-pr-history) | Pobierz trend historii tworzenia PR |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | Pobierz rozkład autorów PR według organizacji |


### x ossinsight pr ls

Wypisz autorów PR


- **Przykłady**:

Pobierz listę autorów PR

```sh
x ossinsight pr ls <owner/repo>
```

Pobierz autorów za 30 dni

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

Pobierz w formacie CSV

```sh
x ossinsight pr ls <owner/repo> --csv
```

Pobierz w formacie JSON

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

Pobierz rozkład autorów PR według krajów


- **Przykłady**:

Pobierz rozkład autorów PR według krajów

```sh
x ossinsight pr countries <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

Pobierz trend historii tworzenia PR


- **Przykłady**:

Pobierz historię tworzenia PR

```sh
x ossinsight pr history <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight pr history <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

Pobierz rozkład autorów PR według organizacji


- **Przykłady**:

Pobierz rozkład autorów PR według organizacji

```sh
x ossinsight pr orgs <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight pr orgs
```