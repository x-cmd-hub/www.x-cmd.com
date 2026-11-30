---
url: /de/mod/ossinsight/issue.md
---
# x ossinsight issue

Issue-Ersteller-Daten des Repositorys abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | Issue-Ersteller auflisten |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | Länderverteilung der Issue-Ersteller abrufen |
| [x ossinsight issue history](#x-ossinsight-issue-history) | Trend der Issue-Erstellungshistorie abrufen |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | Organisationsverteilung der Issue-Ersteller abrufen |


### x ossinsight issue ls

Issue-Ersteller auflisten


- **Beispiele**:

Issue-Ersteller-Liste abrufen

```sh
x ossinsight issue ls <owner/repo>
```

Ersteller für 30 Tage abrufen

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

Im CSV-Format abrufen

```sh
x ossinsight issue ls <owner/repo> --csv
```

Im JSON-Format abrufen

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

Länderverteilung der Issue-Ersteller abrufen


- **Beispiele**:

Länderverteilung der Issue-Ersteller abrufen

```sh
x ossinsight issue countries <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

Trend der Issue-Erstellungshistorie abrufen


- **Beispiele**:

Issue-Erstellungshistorie abrufen

```sh
x ossinsight issue history <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight issue history <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

Organisationsverteilung der Issue-Ersteller abrufen


- **Beispiele**:

Organisationsverteilung der Issue-Ersteller abrufen

```sh
x ossinsight issue orgs <owner/repo>
```

Im JSON-Format abrufen

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Verwendung**:

```sh
x ossinsight issue orgs
```