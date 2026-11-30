---
url: /de/start/startup-analysis.md
---

# Startanalyse

## Ladevorgang

x-cmd wird im Verzeichnis `$HOME/.x-cmd.root/` installiert.

::::ol
:::li Laden der Shell-Konfigurationsdatei
Interaktives bash lädt `$HOME/.bash_profile` oder `$HOME/.bashrc`, worin steht:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # x-cmd starten.
```
:::

:::li X-Startdatei
`$HOME/.x-cmd.root/X` setzt die Version und ermittelt das Codeverzeichnis:
- Setzt die Standardversion `___X_CMD_VERSION_DEFAULT=latest`
- Setzt `___X_CMD_ROOT` auf das passende Installationsverzeichnis der Version
:::

:::li Verzeichnisstruktur der Versionen
- latest, alpha, beta, v1 usw. zeigen auf Verzeichnisse mit 8-stelligen hexadezimalen Versionsnummern
- Die X-Datei im Quellordner lädt das xrc-Modul
- Die hexadezimale Versionsnummer wird vom Kerncode erzeugt und beschreibt die Version genau
:::
::::

## xrc-Modul

Das xrc-Modul übernimmt das eigentliche Laden der Funktionen:

::::ul
:::li Basis-Laden
Lädt die nötigen Funktionen und den Code
:::

:::li Laden der Konfiguration
Lädt die Konfigurationsdateien des Nutzers
:::

:::li Initialisierung der interaktiven Umgebung
- Lädt die Funktionen für die Befehlsvervollständigung
- Richtet Aliase ein
- Lädt das theme-Modul und konfiguriert es
:::
::::
