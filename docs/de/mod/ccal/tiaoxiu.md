---
url: /de/mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

Ab einem Startdatum kommende Feiertage, Wochenenden und Brückentage anzeigen.



Ausgabefelder: Datum, Wochentag, xiuxi (假/工/休), Grund
- 假 = Feiertag (gesetzlicher Feiertag oder benachbarter Feiertags-Wochenende)
- 工 = Arbeitstag (Brückentag)
- 休 = Ruhetag (gewöhnliches Wochenende)


::: tip
TTY gibt eine farbige Tabelle aus / Pipe gibt TSV aus
:::


## Beispiele

Urlaubsplan für die nächsten 30 Tage anzeigen

```sh
x ccal tiaoxiu -n 30
```

Feiertage und Wochenenden des ganzen Jahres anzeigen

```sh
x ccal tiaoxiu -n 365 2026-01
```

Nur Feiertage und Arbeitstage anzeigen, normale Wochenenden ausblenden

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Verwendung

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Startdatum (YYYY-MM-DD, Standard: heute) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-n`, `--count` | Anzahl der Tage im Voraus (Standard: 50) |
| `--hide-plain-rest` | Normale Wochenenden (休) ausschließen, nur Feiertage (假) und Brückentage (工) anzeigen |
| `--yml` | Ausgabe im YML-Listenformat. |
| `--tsv` | Ausgabe im TSV-Format (tabulatorgetrennte Werte) |
| `--csv` | Ausgabe im CSV-Format (kommagetrennte Werte) |
| `--tty` | TTY-Modus erzwingen (Tabellenausgabe) |
