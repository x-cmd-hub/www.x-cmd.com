---
url: /de/mod/humantime.md
---
# x humantime

Konvertiere zwischen Sekunden und einem menschenlesbaren Zeitformat.

Unterstützt die automatische Erkennung des Eingabetyps (Ganzzahlen in lesbares Format, Zeichenfolgen in Sekunden).

Häufig verwendet für die Berechnung von Cache-Ablaufzeiten, die Anzeige von Dauern usw.



Zeiteinheiten: d(Tage), h(Stunden), m(Minuten), s(Sekunden)


::: tip **Automatikmodus**: Zeit direkt eingeben, Typ wird automatisch erkannt
- Ganzzahl (z. B. 3600) → lesbares Format (1h)
- Zeichenfolge (z. B. 2h30m) → Sekunden (9000)



**Explizite Unterbefehle**: fromsec, tosec, toms, in, auto

**Interne Funktionen**: fromsec_, tosec_ (geben einen x_-Wert zurück, keine Ausgabe)



**Einheitenkonvention**:
- d(Tag) h(Stunde) m(Minute) s(Sekunde) — alles klein; `m` ist *immer* Minute (vorgeschrieben durch `x sleep 1m`)
- Monate werden von `tosec_` NICHT unterstützt — Monate sind Kalendersemantik (28/29/30/31 Tage + Schaltjahr 29. Februar); in feste Sekunden umzurechnen wäre eine Lüge
- Jahre (`y`) werden von `tosec_` ebenso NICHT unterstützt
- Für die Kalenderzerlegung `tovar__` (intern) verwenden; Monate nutzen das 2-stellige `mo`, **nicht** das `m`/`M` von strftime — strftime ist eine *Format*-Angabe (`%m` = Monatsziffer eines Zeitpunkts), keine *Einheiten*-Angabe (`1m` = Dauer von 1 Monat); das Übernehmen der Buchstaben ist ein Kategoriefehler
:::


## Beispiele

Beispiel: 3600 Sekunden in ein lesbares Format umwandeln (automatisch erkannt)

```sh
x humantime 3600
```

Beispiel: 2h30m in Sekunden umwandeln (automatisch erkannt)

```sh
x humantime 2h30m
```

Beispiel: den Unterbefehl fromsec explizit zur Konvertierung verwenden

```sh
x humantime fromsec 86400
```

Beispiel: 1 Tag 12 Stunden in Sekunden umwandeln

```sh
x humantime tosec 1d12h
```

Beispiel: prüfen, ob 240 Sekunden innerhalb von 5 Minuten liegen (Exit 0 bedeutet ja)

```sh
x humantime in 5m 240
```

Beispiel: ohne Argumente wird der aktuelle Zeitstempel verwendet (EPOCHSECONDS)

```sh
x humantime
```

Beispiel: unterstützt Sekundenbruchteile (3661,5s = 1h1m1,5s)

```sh
x humantime 3661.5
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x humantime fromsec](/de/mod/humantime/fromsec.md) | Sekunden in ein lesbares Format umwandeln (z. B. 3600 → 1h) |
| [x humantime tosec](/de/mod/humantime/tosec.md) | Lesbares Format in Sekunden umwandeln (standardmäßig ganzzahlig, mit --decimal als Fließkommazahl) |
| [x humantime toms](/de/mod/humantime/toms.md) | Lesbares Format in Millisekunden umwandeln (z. B. 2h30m → 9000000) |
| [x humantime in](/de/mod/humantime/in.md) | Prüfen, ob die angegebenen Sekunden im angegebenen Zeitbereich liegen |
| [x humantime auto](/de/mod/humantime/auto.md) | Eingabetyp automatisch erkennen und umwandeln (Standardunterbefehl) |
