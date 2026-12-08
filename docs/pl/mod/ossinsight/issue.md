---
url: /pl/mod/ossinsight/issue.md
---
# x ossinsight issue

Pobierz dane autorów issues repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | Wypisz autorów issues |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | Pobierz rozkład autorów issues według krajów |
| [x ossinsight issue history](#x-ossinsight-issue-history) | Pobierz trend historii tworzenia issues |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | Pobierz rozkład autorów issues według organizacji |


### x ossinsight issue ls

Wypisz autorów issues


- **Przykłady**:

Pobierz listę autorów issues

```sh
x ossinsight issue ls <owner/repo>
```

Pobierz autorów za 30 dni

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

Pobierz w formacie CSV

```sh
x ossinsight issue ls <owner/repo> --csv
```

Pobierz w formacie JSON

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

Pobierz rozkład autorów issues według krajów


- **Przykłady**:

Pobierz rozkład autorów issues według krajów

```sh
x ossinsight issue countries <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

Pobierz trend historii tworzenia issues


- **Przykłady**:

Pobierz historię tworzenia issues

```sh
x ossinsight issue history <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight issue history <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

Pobierz rozkład autorów issues według organizacji


- **Przykłady**:

Pobierz rozkład autorów issues według organizacji

```sh
x ossinsight issue orgs <owner/repo>
```

Pobierz w formacie JSON

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Użycie**:

```sh
x ossinsight issue orgs
```