---
url: /de/mod/scorecard/cookbook-1.md
---

# x scorecard - OpenSSF Scorecard Sicherheitsbewertung

OpenSSF Scorecard ist ein Projekt der Open Source Security Foundation (OpenSSF), das die Bewertung der Sicherheit und der Einhaltung von Best Practices bei Open-Source-Projekten automatisiert. Das Modul `x scorecard` kapselt den API-Dienst scorecard.dev in einfachere Befehle und macht es Entwicklern und Nutzern leichter, mit Scorecard mögliche Sicherheitsrisiken zu erkennen.

## Hilfe anzeigen

Führe den Befehl `x scorecard help` aus, um Hilfe zu allen verfügbaren Unterbefehlen und Optionen zu erhalten.

## Sicherheitsbewertung eines Projekts ansehen (info/i)

Mit dem Unterbefehl `info` oder `i` siehst du die OpenSSF-Scorecard-Bewertung eines bestimmten Open-Source-Projekts. Du kannst die Projektadresse angeben, etwa die Adresse eines GitHub-Repositorys.

```bash
x scorecard info github.com/ossf/scorecard
```

Dieser Befehl zeigt die Bewertungsergebnisse des Projekts an. Mit den Parametern `--json`, `--yaml` und `--csv` kannst du außerdem das Ausgabeformat festlegen:

```bash
x scorecard info --json github.com/ossf/scorecard  # Ausgabe im JSON-Format
x scorecard info --yaml github.com/ossf/scorecard  # Ausgabe im YAML-Format
x scorecard info --csv github.com/ossf/scorecard   # Ausgabe im CSV-Format
```

## Unterstützte Projekte durchsuchen (search/s)

Mit dem Unterbefehl `search` oder `s` suchst du nach Open-Source-Projekten, die von OpenSSF Scorecard unterstützt werden. Du kannst Suchbegriffe angeben:

```bash
x scorecard search kubernetes
```

## Projektreport öffnen (open)

Mit dem Unterbefehl `open` öffnest du den OpenSSF-Scorecard-Report eines bestimmten Projekts:

```bash
x scorecard open github.com/ossf/scorecard
```

Damit wird die Report-Seite des Projekts geöffnet (sofern dein System einen Standardbrowser eingerichtet hat).

## Lokalen Index aktualisieren (update)

Der Unterbefehl `update` aktualisiert die lokalen Scorecard-Indexdaten, damit du stets die neuesten Projektinformationen hast:

```bash
x scorecard update
```

## Beispiele

::::ul
:::li OpenSSF Scorecard eines Projekts anzeigen
`x scorecard info github.com/ossf/scorecard`
:::

:::li Nach Projekten mit dem Stichwort "kubernetes" suchen
`x scorecard search kubernetes`
:::

:::li OpenSSF-Scorecard-Report eines Projekts öffnen
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard hilft dir, die Sicherheit von Open-Source-Projekten zu bewerten
:::

## Weitere Informationen

Besuche [https://x-cmd.com](https://x-cmd.com) für weitere Informationen.
