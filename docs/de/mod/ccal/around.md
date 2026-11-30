---
url: /de/mod/ccal/around.md
---
# x ccal around

±7 Tage um ein angegebenes Datum anzeigen (insgesamt 15 Tage), mit Kalenderdaten auf Tagesebene.



Angebotene Daten: Datum, Monddatum, jianchu (值星), Wochentag, jieqi (Solarterm), xiuxi (休/工), yi (宜), ji (忌), Feiertag


::: tip
TTY gibt eine Tabelle aus / Pipe gibt TSV aus
:::


## Verwendung

```sh
x ccal around [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datum (YYYY-MM-DD, Standard: heute) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Ausgabe im YML-Listenformat. Jeder Eintrag beginnt mit '- ' und ergibt so eine gültige YAML-Liste. |
| `--tsv` | Ausgabe im TSV-Format (tabulatorgetrennte Werte) |
| `--csv` | Ausgabe im CSV-Format (kommagetrennte Werte) |
| `--tty` | TTY-Modus erzwingen (Tabellenausgabe) |
