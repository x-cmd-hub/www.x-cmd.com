---
url: /de/mod/ossinsight.md
---
# x ossinsight

CLI von ossinsight


::: tip OSSInsight liefert Einblicke in Open-Source-Projekte auf GitHub.
API-Basis: https://api.ossinsight.io/v1
- Verwende `x ossinsight trend ls`, um Trend-Repositories zu erhalten
- Verwende `x ossinsight collection ls`, um alle Collections aufzulisten
- Verwende `x ossinsight stargazer ls <repo>`, um Stargazer-Statistiken zu erhalten
:::


## Beispiele

Alle Collections auflisten (interaktive Standardtabelle)

```sh
x ossinsight collection ls
```

Beliebte Collections auflisten

```sh
x ossinsight collection hot
```

Repository-Ranking einer Collection abrufen

```sh
x ossinsight collection ranking <id> --type stars
```

Repositorys einer Collection auflisten

```sh
x ossinsight collection repos <id>
```

Trend-Repositories auflisten (interaktive Standardtabelle)

```sh
x ossinsight trend ls
```

Trend-Repositories für 7 Tage abrufen

```sh
x ossinsight trend ls --period 7d
```

Nach Python-Sprache filtern

```sh
x ossinsight trend ls --language python
```

Stargazer-Liste für ein Repository abrufen

```sh
x ossinsight stargazer ls <owner/repo>
```

Länderverteilung der Stargazer abrufen

```sh
x ossinsight stargazer countries <owner/repo>
```

Stargazer-Verlaufstrend abrufen

```sh
x ossinsight stargazer history <owner/repo>
```

Organisationsverteilung der Stargazer abrufen

```sh
x ossinsight stargazer orgs <owner/repo>
```

Issue-Ersteller auflisten

```sh
x ossinsight issue ls <owner/repo>
```

Länderverteilung der Issue-Ersteller abrufen

```sh
x ossinsight issue countries <owner/repo>
```

Issue-Erstellungshistorie abrufen

```sh
x ossinsight issue history <owner/repo>
```

Organisationsverteilung der Issue-Ersteller abrufen

```sh
x ossinsight issue orgs <owner/repo>
```

PR-Ersteller auflisten

```sh
x ossinsight pr ls <owner/repo>
```

Länderverteilung der PR-Ersteller abrufen

```sh
x ossinsight pr countries <owner/repo>
```

PR-Erstellungshistorie abrufen

```sh
x ossinsight pr history <owner/repo>
```

Organisationsverteilung der PR-Ersteller abrufen

```sh
x ossinsight pr orgs <owner/repo>
```

Aktuelle Konfiguration anzeigen

```sh
x ossinsight cfg ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight cfg](/de/mod/ossinsight/cfg.md) | ossinsight-Modulkonfiguration verwalten |
| [x ossinsight collection](/de/mod/ossinsight/collection.md) | Collections-Daten abrufen |
| [x ossinsight trend](/de/mod/ossinsight/trend.md) | Trend-Repositories abrufen |
| [x ossinsight stargazer](/de/mod/ossinsight/stargazer.md) | Stargazer-Daten des Repositorys abrufen |
| [x ossinsight issue](/de/mod/ossinsight/issue.md) | Issue-Ersteller-Daten des Repositorys abrufen |
| [x ossinsight pr](/de/mod/ossinsight/pr.md) | PR-Ersteller-Daten des Repositorys abrufen |
