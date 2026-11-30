---
url: /de/mod/ccal.md
---
# x ccal

Das Modul ccal ist ein terminalbasiertes Kalenderwerkzeug für chinesischsprachige Benutzer.

Es bietet eine klare Gegenüberstellung von gregorianischem und Mondkalender, einschließlich Solartermen,

traditionellen chinesischen Feiertagen, dem 60er-Zyklus (Himmelsstämme und Erdzweige),

dem Sechs-Tage-Zyklus sowie täglichen Almanach-Hinweisen zu günstigen und ungünstigen Tätigkeiten.

Ideal, um chinesische Feste nachzuschlagen oder den traditionellen Kalender für die Tagesplanung zu nutzen.



KI-Agent bereit:
- Strukturierte Ausgabe (YML/TSV/CSV), entwickelt für KI-Parsing und Werkzeugintegration
- Umfangreiche Tiaoxiu-Daten (Feiertage, Brückentage, Wochenendregelungen)
- Offline-first: Mondkalenderdaten mitgeliefert, keine externen API-Aufrufe nötig
- Genaue Umrechnung von Monddaten einschließlich Schaltmonaten
- Ganzjährige Feiertagsplanung für Agenten mit Terminbewusstsein


::: tip Automatische Erkennung des Ausgabemodus:
- TTY (Terminal): farbige Tabellenausgabe
- Pipe/kein TTY: YML- oder TSV-Ausgabe (von KI parsebar)

Mit --yml&#124;--tsv&#124;--csv&#124;--tty lässt sich das Format erzwingen
:::


## Beispiele

Kalender interaktiv ansehen (entspricht 'x ccal fz')

```sh
x ccal
```

Kalender für den 9. Mai 2026 anzeigen

```sh
x ccal info --yml 2026-05-09
```

Heutigen Kalender anzeigen

```sh
x ccal t
```

Monatsdaten für Mai 2026 auflisten

```sh
x ccal ls --yml 2026-05
```

Jahresdaten für 2026 auflisten

```sh
x ccal ls --yml 2026
```

±7 Tage um den 9. Mai 2026 anzeigen

```sh
x ccal around --yml 2026-05-09
```

Anstehende Feiertage und Wochenenden ab Mai 2026 anzeigen

```sh
x ccal tiaoxiu --yml 2026-05-01
```

Urlaubsplan für die nächsten 30 Tage anzeigen

```sh
x ccal tiaoxiu -n 30
```

Feiertage für das ganze Jahr 2026 anzeigen

```sh
x ccal tiaoxiu -n 365 2026-01
```

Nur Feiertage und Arbeitstage anzeigen, normale Wochenenden ausblenden

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

Solartermine, Feiertage und Brückentage je Monat interaktiv ansehen

```sh
x ccal fzm
```

## Verwendung

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cfg` | Konfiguration für Wochentagsbenennung, Anzeige günstiger/ungünstiger Tätigkeiten usw. |
| `--cur` | Verwaltung der aktuellen Sitzungsstandardwerte für ccal |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ccal fz](/de/mod/ccal/fz.md) | Mit fzf eine interaktive Kalenderoberfläche bereitstellen, mit der man schnell zu bestimmten Daten oder Feiertagen springen kann |
| [x ccal fzm](/de/mod/ccal/fzm.md) | Solartermine, Feiertage und Brückentage je Monat interaktiv ansehen |
| [x ccal fzy](/de/mod/ccal/fzy.md) | Die Daten der traditionellen Feste, die Tierkreiszeichen und die Schaltmonate jedes Jahres interaktiv ansehen |
| [x ccal around](/de/mod/ccal/around.md) | ±7 Tage um ein angegebenes Datum anzeigen (insgesamt 15 Tage), mit Kalenderdaten auf Tagesebene.



Angebotene Daten: Datum, Monddatum, jianchu (值星), Wochentag, jieqi (Solarterm), xiuxi (休/工), yi (宜), ji (忌), Feiertag |
| [x ccal tiaoxiu](/de/mod/ccal/tiaoxiu.md) | Ab einem Startdatum kommende Feiertage, Wochenenden und Brückentage anzeigen.



Ausgabefelder: Datum, Wochentag, xiuxi (假/工/休), Grund
- 假 = Feiertag (gesetzlicher Feiertag oder benachbarter Feiertags-Wochenende)
- 工 = Arbeitstag (Brückentag)
- 休 = Ruhetag (gewöhnliches Wochenende) |
| [x ccal info](/de/mod/ccal/info.md) | Detaillierte Kalenderinformationen für ein angegebenes Datum anzeigen, standardmäßig der heutige Tag.



Angebotene Felder: Datum, Monddatum, Mondmonatslänge, jianchu (值星), Wochentag,

bazi (干支), jieqi (Solarterm), jieqi_next, Feiertag, xiuxi (休/工), yi (宜), ji (忌) |
| [x ccal ls](/de/mod/ccal/ls.md) | Kalenderdaten in verschiedenen Formaten auflisten (Tages-/Wochen-/Monats-/Jahresansicht).



Angebotene Daten:
- Tages-/Monatsansicht: Datum, Monddatum, jianchu (值星), Wochentag, jieqi, xiuxi (休/工), yi (宜), ji (忌), Feiertag
- Monatsübersicht: Jahr_Monat, jieqi-Liste, tiaoxiu_xiu (Feiertage), tiaoxiu_gong (Arbeitstage)
- Jahresansicht: Jahr, xuanyuan, Tierkreiszeichen, Schaltmonate, chunjie, qingming, duanwu, zhongqiu |
| [x ccal update](/de/mod/ccal/update.md) | Ressourcendaten von ccal aktualisieren |
| [x ccal datadir](/de/mod/ccal/datadir.md) | Lokalen Pfad der ccal-Ressourcendaten und die Download-URL anzeigen.

Wenn die Daten noch nicht installiert sind, werden Installationshinweis und URL ausgegeben. |
