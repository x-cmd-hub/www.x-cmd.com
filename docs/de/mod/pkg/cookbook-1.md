---
url: /de/mod/pkg/cookbook-1.md
---

# x pkg - Kommandozeilenwerkzeuge herunterladen und verwalten

Macht dir die Installation von Kommandozeilenwerkzeugen Sorgen? Willst du dich nicht mit komplexen Paketmanagern herumschlagen? `x pkg` ist genau für dich gemacht! Über 500 ausgewählte Werkzeuge, keine Root-Rechte nötig, Installation per Klick und sofort einsatzbereit.

## Schnellstart

Werkzeuge installierst du mit einer einzigen Zeile:

```sh
x pkg install jq       # jq installieren
x pkg install fzf     # fzf installieren
x pkg install bat     # bat installieren
```

## Drei Nutzungsarten

`x pkg` bietet flexible Möglichkeiten:

::::ul
:::li Direkte Ausführung
Keine Installation, direkter Aufruf, keine Verschmutzung der Umgebung
```sh
x jq '.foo' data.json
```
:::

:::li Nutzung in der Sitzung
In der aktuellen Shell-Sitzung verfügbar
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li Globale Installation
Dauerhaft in PATH aufgenommen, in allen Shells verfügbar
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## Werkzeugsuche

Unsicher, ob das gesuchte Werkzeug dabei ist? Suche zuerst:

```sh
x pkg search json      # Nach JSON-bezogenen Werkzeugen suchen
x pkg search git       # Nach Git-bezogenen Werkzeugen suchen
x pkg ls               # Alle verfügbaren Werkzeuge auflisten
```

## Werkzeugverwaltung

Die Verwaltung installierter Werkzeuge ist ebenso einfach:

```sh
x pkg ls installed     # Installierte Werkzeuge ansehen
x pkg rm <tool>        # Werkzeug deinstallieren
x pkg upgrade          # Werkzeuge aktualisieren
```

## Werkzeugkategorien

`x pkg` sammelt verschiedene häufig genutzte Werkzeuge:

*   **Entwicklungswerkzeuge**: git, docker, kubectl
*   **Textverarbeitung**: jq, yq, fzf, bat
*   **Systemwerkzeuge**: htop, btop, curl, wget
*   **Netzwerkwerkzeuge**: httpie, curlie

::: tip
Alle Werkzeuge sind getestet und optimiert, damit sie auf unterschiedlichen Plattformen stabil laufen. Über Abhängigkeitsprobleme musst du dir keine Gedanken machen!
:::
