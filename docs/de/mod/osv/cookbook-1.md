---
url: /de/mod/osv/cookbook-1.md
---

# x osv - Scannen und Abfragen von Open-Source-Schwachstellen

Das Modul `x osv` ist ein Kommandozeilenwerkzeug für die Interaktion mit dem OSV-Projekt (Open Source Vulnerabilities). Das OSV-Projekt will eine einheitliche und leicht zugängliche Datenbank für Schwachstellen in Open-Source-Software bereitstellen, die offizielle Website ist [https://osv.dev](https://osv.dev). `x osv` hilft Entwicklern und Nutzern, Open-Source-Schwachstellen leicht zu finden, und integriert Schwachstellen-Scanner, um Sicherheitsprobleme in Software besser anzugehen.

::: tip
OSV ist eine Open-Source-Schwachstellendatenbank, die mehrere Ökosysteme unterstützt, darunter PyPI, npm, Go und weitere.
:::

## Schwachstelleninformationen abfragen

Mit `x osv q` fragst du die Schwachstellen für ein bestimmtes Paket und eine bestimmte Version ab. Du kannst den Paketnamen (`-p` oder `--pkg`), die Versionsnummer (`-v` oder `--version`) oder den Commit-Hash (`-c` oder `--commit`) angeben, um die Abfrage auszuführen.

```bash
# Schwachstellen für jq in Version 1.7.1 abfragen
x osv q -p jq -v 1.7.1

# Schwachstellen für OSS-Fuzz und jq abfragen
x osv q -p OSS-Fuzz,jq

# Schwachstellen für einen bestimmten Commit abfragen
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Details zu einer Schwachstelle abrufen

Mit `x osv vuln` holst du detaillierte Informationen zu einer bestimmten Schwachstellen-ID. Du kannst die Schwachstellen-ID direkt eingeben (z. B. `OSV-2020-111`, Groß- und Kleinschreibung spielt keine Rolle) und optional mit `--json` oder `--yml` das Ausgabeformat festlegen.

```bash
# Schwachstelleninformationen für OSV-2020-111 abrufen
x osv vuln OSV-2020-111

# Schwachstelleninformationen für OSV-2020-111 abrufen und als JSON ausgeben
x osv vuln --json OSV-2020-111
```

## Unterstützte Ökosysteme auflisten

Der Befehl `x osv eco` listet alle Ökosysteme auf, die OSV unterstützt.

```bash
x osv eco
```

## Mit osv-scanner nach Schwachstellen suchen

Der Befehl `x osv scanner` nutzt das Werkzeug `osv-scanner`, um verschiedene Medien (etwa Projektverzeichnisse, Dateien) auf Abhängigkeiten zu untersuchen und die Ergebnisse mit der OSV-Datenbank abzugleichen.

```bash
# Abhängigkeiten im Projektverzeichnis scannen
x osv scanner project/dir/

# Bestimmte Dateien scannen (z. B. requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
Der Befehl `osv scanner fix` (experimentelle Funktion) durchsucht Manifeste und/oder Lock-Dateien nach Schwachstellen und schlägt Korrekturen vor
:::

## SARIF-Berichte erzeugen

Der Befehl `x osv sarif` nutzt `osv-scanner`, um systemweit installierte Pakete oder lokale Projektabhängigkeiten zu scannen und einheitliche SARIF-Berichte (Static Analysis Results Interchange Format) zu erzeugen. Du kannst verschiedene Paketmanager wählen (z. B. `dpkg`, `apk`, `pip`, `npm`, `docker`) und das Ausgabeformat festlegen (z. B. `--json`, `--yml`, `--csv`).

```bash
# dpkg-Pakete scannen und SARIF-Bericht erzeugen
x osv sarif dpkg

# npm-Projektabhängigkeiten im angegebenen Verzeichnis scannen und SARIF-Bericht im JSON-Format erzeugen
x osv sarif npm project/dir/ --json

# pip-Projektabhängigkeiten im angegebenen Verzeichnis scannen und SARIF-Bericht erzeugen
x osv sarif pip project/dir/
```

::: tip
Der Befehl `x osv sarif auto` (experimentelle Funktion) scannt System- und Projektschwachstellen automatisch (derzeit wird nur das automatische Scannen von pip- und npm-Projekten unterstützt)
:::

## Auf der osv.dev-Website suchen

Der Befehl `x osv :` (mit `:` als Präfix) sucht auf der osv.dev-Website nach dem angegebenen Inhalt. Der Befehl `x osv ::` (mit `::` als Präfix) sucht auf der osv.dev-Website nach dem angegebenen Inhalt und fasst die Ergebnisse mit KI zusammen.

```bash
# Auf der osv.dev-Website nach Schwachstellen rund um "git" suchen
x osv : git

# Auf der osv.dev-Website nach "git" suchen und mit KI zusammenfassen
x osv :: git
```

## Zusammenfassung

`x osv` liefert einen vollständigen Werkzeugkasten zum Abfragen, Scannen und Analysieren von Schwachstellen in Open-Source-Software. Indem du verschiedene Befehle und Parameter kombinierst, kannst du Sicherheitsprobleme in deinen Projekten effizient verwalten und beheben. Besuche [https://x-cmd.com](https://x-cmd.com) für weitere Informationen.
