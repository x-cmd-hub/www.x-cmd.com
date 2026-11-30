---
url: /de/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

Stargazer-Daten des Repositorys abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | Stargazer des Repositorys auflisten |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | Länderverteilung der Stargazer abrufen |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | Stargazer-Verlaufstrend abrufen |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | Organisationsverteilung der Stargazer abrufen |


### x ossinsight stargazer ls

Stargazer des Repositorys auflisten


- **Beispiele**:

Stargazer-Liste für ein Repository abrufen

```sh
x ossinsight stargazer ls <owner/repo>
```

Stargazer für 30 Tage abrufen

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

Stargazer im CSV-Format abrufen

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

Stargazer im JSON-Format abrufen

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

Länderverteilung der Stargazer abrufen


- **Beispiele**:

Länderverteilung der Stargazer abrufen

```sh
x ossinsight stargazer countries <owner/repo>
```

Verteilung für 7 Tage abrufen

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

Im JSON-Format abrufen

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

Stargazer-Verlaufstrend abrufen


- **Beispiele**:

Stargazer-Verlauf abrufen

```sh
x ossinsight stargazer history <owner/repo>
```

Verlauf für 30 Tage abrufen

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

Im JSON-Format abrufen

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

Organisationsverteilung der Stargazer abrufen


- **Beispiele**:

Organisationsverteilung der Stargazer abrufen

```sh
x ossinsight stargazer orgs <owner/repo>
```

Zweite Seite abrufen

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

Im JSON-Format abrufen

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight stargazer orgs
```