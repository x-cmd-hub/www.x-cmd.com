---
url: /de/mod/osv.md
---
# x osv

Das `osv`-Modul ist die CLI für das Projekt OSV (Open Source Vulnerabilities). Es dient hauptsächlich zum Abrufen von Informationen über Schwachstellen in Open-Source-Software sowie zur Integration von Schwachstellen-Scannern, um Entwicklern und Benutzern zu helfen, Sicherheitsprobleme in Software besser zu bewältigen.

OSV ist ein von Google initiiertes Open-Source-Projekt, das eine einheitliche und leicht zugängliche Datenbank für Schwachstellen in Open-Source-Software bereitstellen soll. Die offizielle Website ist https://osv.dev.

## Beispiele

Informationen zu einer angegebenen Schwachstellen-ID abrufen ( osv-*, cve-* usw. Groß-/Kleinschreibung wird nicht beachtet )

```sh
x osv osv-2020-111
```

Mit osv-scanner systemweit installierte Pakete oder die Abhängigkeiten lokaler Projekte scannen und einen einheitlichen SARIF-Bericht erzeugen

```sh
x osv sarif
```

Die Abhängigkeiten der pip-Projekte im angegebenen Verzeichnis scannen und einen einheitlichen SARIF-Bericht im JSON-Format erzeugen

```sh
x osv sarif pip --json "<project dir>"
```

Schwachstellen der angegebenen Version der Software abfragen

```sh
x osv q -p jq -v 1.7.1
```

Schwachstellen des angegebenen Programms abfragen

```sh
x osv q -p OSS-Fuzz,jq
```

Informationen zu OSV-2020-111 abrufen und im JSON-Format ausgeben.

```sh
x osv vuln --json OSV-2020-111
```

Auf der Website osv.dev nach git-bezogenen Schwachstellen suchen.

```sh
x osv : git
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x osv ls](/de/mod/osv/ls.md) | Alle Cloud Storage auflisten |
| [x osv q](/de/mod/osv/q.md) | Schwachstellen für ein angegebenes Paket und eine Version abfragen |
| [x osv eco](/de/mod/osv/eco.md) | Von OSV unterstützte Ökosysteme auflisten |
| [x osv scanner](/de/mod/osv/scanner.md) | Mit osv-scanner nach Schwachstellen suchen |
| [x osv sarif](/de/mod/osv/sarif.md) | Mit osv-scanner systemweit installierte Pakete oder die Abhängigkeiten lokaler Projekte scannen und einen einheitlichen SARIF-Bericht erzeugen |
| [x osv vuln](/de/mod/osv/vuln.md) | Informationen zu einer angegebenen Schwachstellen-ID abrufen |
| [x osv ddgo](/de/mod/osv/ddgo.md) | Die Website osv.dev nach den angegebenen Inhalten durchsuchen |
| [x osv ddgoai](/de/mod/osv/ddgoai.md) | Auf der Website osv.dev nach bestimmten Inhalten suchen und sie mit KI zusammenfassen |
