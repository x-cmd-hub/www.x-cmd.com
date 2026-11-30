---
url: /de/mod/ossinsight/pr.md
---
# x ossinsight pr

PR-Ersteller-Daten des Repositorys abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | PR-Ersteller auflisten |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | Länderverteilung der PR-Ersteller abrufen |
| [x ossinsight pr history](#x-ossinsight-pr-history) | Trend der PR-Erstellungshistorie abrufen |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | Organisationsverteilung der PR-Ersteller abrufen |


### x ossinsight pr ls

PR-Ersteller auflisten


- **Beispiele**:

PR-Ersteller-Liste abrufen

```sh
x ossinsight pr ls <owner/repo>
```

Ersteller für 30 Tage abrufen

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

Im CSV-Format abrufen

```sh
x ossinsight pr ls <owner/repo> --csv
```

Im JSON-Format abrufen

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

Länderverteilung der PR-Ersteller abrufen


- **Beispiele**:

Länderverteilung der PR-Ersteller abrufen

```sh
x ossinsight pr countries <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

Trend der PR-Erstellungshistorie abrufen


- **Beispiele**:

PR-Erstellungshistorie abrufen

```sh
x ossinsight pr history <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight pr history <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

Organisationsverteilung der PR-Ersteller abrufen


- **Beispiele**:

Organisationsverteilung der PR-Ersteller abrufen

```sh
x ossinsight pr orgs <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight pr orgs
```