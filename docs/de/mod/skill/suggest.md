---
url: /de/mod/skill/suggest.md
---
# x skill suggest

Passende Skills basierend auf dem Projektkontext empfehlen


::: tip Liest Projektkontextdateien → holt die Liste der aktiven Skills →
holt die Liste aller verfügbaren Skills → die KI empfiehlt passende Skills.

Erfordert, dass der entsprechende Agent installiert ist.
:::


## Verwendung

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--agent` |  | KI-Agententyp angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--app` | Interaktive Auswahl und Anwendung |
| `--print` | Nur Empfehlungsliste ausgeben |
| `--auto` | Alle Empfehlungen automatisch anwenden |
| `--fit` | Pfad der aktuellen Agent-Konfigurationsdatei ermitteln |
