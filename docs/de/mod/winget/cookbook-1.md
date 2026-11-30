---
url: /de/mod/winget/cookbook-1.md
---

# x winget - Effizienter Windows-Paketmanager

## Einführung

Das Modul `x winget` bietet eine effiziente Paketverwaltung für Entwickler und Systemadministratoren unter Windows. Es läuft in Terminals wie WSL2 oder Git Bash, sodass du das Kommandozeilenwerkzeug `winget` nutzen kannst, um Windows-Programme zu installieren, zu aktualisieren und zu deinstallieren, ohne PowerShell zu öffnen. `x winget` vereinfacht den Paketmanagement-Workflow unter Windows, steigert die Effizienz und lässt dich dich stärker auf Entwicklungstasks konzentrieren.

## Kernfunktionen

`x winget` bringt die folgenden Hauptfunktionen mit:

::::ul
:::li Nahtlose Integration
Nutze winget-Befehle direkt in WSL2- oder Git-Bash-Terminals, ohne die Terminals wechseln zu müssen
:::

:::li Integration der winget-Befehle
Rufe winget-Befehle direkt auf, um Software schnell zu installieren, zu aktualisieren und zu deinstallieren
:::

:::li Konfiguration der Spiegelquellen
Eingebaute Spiegelquellen-Konfiguration für Nutzer im chinesischen Festland, mit Umschalten auf heimische Spiegel (etwa USTC) per Klick, um die Download-Geschwindigkeit zu erhöhen
:::

:::li Leistungsstarke Autovervollständigung
Bietet eine leistungsstarke Vervollständigung von Befehlen und Parametern, die die Bedienung angenehmer macht
:::

:::li Proxy-Konfiguration
Unterstützt das Setzen von Proxy-Servern für Umgebungen mit eingeschränktem Netzwerkzugriff
:::

:::li Suchfunktion
Integriert die DuckDuckGo-Suche, um Informationen über Software zu finden. Zwei Suchmodi stehen zur Verfügung:
- `x winget : <keyword>`: Suchbegriffe auf learn.microsoft.com und github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: Nutzt DuckDuckGo und das KI-Modul, um Suchergebnisse zusammenzufassen und zu filtern
:::
::::

## Schnellstart

### Software installieren

Mit dem Befehl `install` oder `add` installierst du Software:

```bash
x winget install 7zip
```

Damit wird 7-Zip über `winget` installiert. Mit dem Parameter `-i` oder `--installed` listest du installierte Software auf, mit `-a` oder `--all` alle verfügbaren Pakete.

### Spiegelquellen verwalten

Mit dem Befehl `mirror` verwaltest du die Spiegelquellen von `winget`:

- USTC-Spiegelquelle setzen:

```bash
x winget mirror set ustc
```

- Alle verfügbaren Spiegelquellen auflisten:

```bash
x winget mirror ls
```

- Aktuelle Spiegelquelle anzeigen:

```bash
x winget mirror current
```

- Spiegelquelle entfernen:

```bash
x winget mirror unset ustc  # USTC-Spiegel entfernen
x winget mirror unset all   # Alle Spiegelquellen zurücksetzen
```

### Proxy setzen

Mit dem Befehl `proxy` setzt du den Proxy von `winget`:

- Proxy setzen:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Temporären Proxy setzen (gilt nur für die aktuelle Shell):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Installierte Software auflisten

Mit dem Befehl `ls` oder `list` listest du installierte Software auf:

```bash
x winget ls
x winget ls -i # Dasselbe wie x winget ls --installed
```

Mit dem Befehl `la` listest du alle verfügbaren Pakete auf:

```bash
x winget la
```

### DuckDuckGo-Suche nutzen

Mit den Befehlen `:` oder `::` suchst du über DuckDuckGo:

- Einfache Suche:

```bash
x winget : 7zip
```

- KI-gestützte Suche:

```bash
x winget :: "winget source"
```

### Native winget-Befehle ausführen

Mit `--` führst du native `winget`-Befehle aus:

```bash
x winget -- search notepad++
```

## Zusammenfassung

Das Modul `x winget` bietet eine einfache, aber mächtige Schnittstelle für das Verwalten von Windows-Paketen. Mit seinen Funktionen verwaltest du Software auf deinem Windows-System effizienter. Mehr Infos gibt es unter [https://x-cmd.com](https://x-cmd.com).
