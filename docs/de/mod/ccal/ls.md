---
url: /de/mod/ccal/ls.md
---
# x ccal ls

Kalenderdaten in verschiedenen Formaten auflisten (Tages-/Wochen-/Monats-/Jahresansicht).



Angebotene Daten:
- Tages-/Monatsansicht: Datum, Monddatum, jianchu (值星), Wochentag, jieqi, xiuxi (休/工), yi (宜), ji (忌), Feiertag
- Monatsübersicht: Jahr_Monat, jieqi-Liste, tiaoxiu_xiu (Feiertage), tiaoxiu_gong (Arbeitstage)
- Jahresansicht: Jahr, xuanyuan, Tierkreiszeichen, Schaltmonate, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY gibt eine Tabelle aus / Pipe gibt TSV aus
:::


## Verwendung

```sh
x ccal ls [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datum (YYYY-MM-DD), Monat (YYYY-MM) oder Jahr (YYYY). Standard: laufender Monat. |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Ausgabe im YML-Listenformat. Jeder Eintrag beginnt mit '- ' und ergibt so eine gültige YAML-Liste. |
| `--tsv` | Ausgabe im TSV-Format (tabulatorgetrennte Werte) |
| `--csv` | Ausgabe im CSV-Format (kommagetrennte Werte) |
| `--tty` | TTY-Modus erzwingen (Tabellenausgabe) |
