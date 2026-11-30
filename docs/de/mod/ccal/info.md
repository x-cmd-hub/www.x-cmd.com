---
url: /de/mod/ccal/info.md
---
# x ccal info

Detaillierte Kalenderinformationen für ein angegebenes Datum anzeigen, standardmäßig der heutige Tag.



Angebotene Felder: Datum, Monddatum, Mondmonatslänge, jianchu (值星), Wochentag,

bazi (干支), jieqi (Solarterm), jieqi_next, Feiertag, xiuxi (休/工), yi (宜), ji (忌)


::: tip
TTY gibt einen farbigen Kalender aus / Pipe gibt YML aus
:::


## Verwendung

```sh
x ccal info [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datum (YYYY-MM-DD, Standard: heute) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Ausgabe im YML-Format (Schlüssel: Wert). Ideal für die KI-Auswertung aus der Pipe. |
| `--tsv` | Ausgabe im TSV-Format (tabulatorgetrennte Werte) |
| `--csv` | Ausgabe im CSV-Format (kommagetrennte Werte) |
| `--tty` | TTY-Modus erzwingen (Ausgabe als farbiger Kalender) |
