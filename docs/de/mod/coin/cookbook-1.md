---
url: /de/mod/coin/cookbook-1.md
---

# x coin - CoinCap-Plattforminformationen ansehen

Das Modul `x coin` ist ein leistungsfähiges Kommandozeilenwerkzeug, mit dem du bequem auf Kryptowährungsinformationen der Plattform CoinCap zugreifen und sie ansehen kannst. Ohne mühsame Web-Operationen holst du dir die Daten, die du brauchst, mit einfachen Befehlen.

::: tip
Da die benötigte Public API derzeit nicht verfügbar ist, funktioniert das coin-Modul momentan nicht. Wir suchen nach Alternativen, bleib auf dem Laufenden
:::

## Schnellstart

Nach der Installation von `x-cmd` kannst du direkt den Befehl `x coin` verwenden. Das Modul bietet mehrere Wege, sich die Informationen der Plattform CoinCap anzusehen: interaktive Anwendung, CSV-Format und JSON-Format.

### Interaktive Anwendung (`--app`)

Du möchtest die Daten intuitiver ansehen? Mit dem Parameter `--app` startest du die interaktive Anwendung:

```bash
x coin --app
```

Diese Anwendung bietet dir eine freundliche Oberfläche, über die du ganz leicht Echtzeitinformationen zu den verschiedenen Kryptowährungen durchstöbern kannst.


### CSV-Format (`--csv`)

Wenn du die Daten in Tabellenkalkulationen oder andere Datenanalysewerkzeuge importieren musst, kannst du mit dem Parameter `--csv` die Daten im CSV-Format exportieren:

```bash
x coin --csv > coin_data.csv
```

Damit werden die Kryptowährungsinformationen der Plattform CoinCap in der Datei `coin_data.csv` gespeichert.


### JSON-Format (`--json`)

Wenn du JSON-Daten bevorzugst, kannst du den Parameter `--json` verwenden:

```bash
x coin --json
```

Damit werden die Kryptowährungsinformationen der Plattform CoinCap im JSON-Format ausgegeben, was die programmatische Verarbeitung erleichtert.


## Fortgeschrittene Nutzung (kann eventuell unterstützt werden)

Künftige Versionen könnten noch ausgereiftere Funktionen bieten, zum Beispiel:

:::: ul
::: li **Filtern und Sortieren**
Zeilen anhand von Kennzahlen wie Marktkapitalisierung oder Preis eingrenzen oder ordnen.
:::
::: li **Eigene Felder**
Wähle aus, welche Spalten ausgegeben werden, damit die Tabelle kompakt bleibt.
:::
::: li **Aktualisierungsintervall**
Lass intensive Nutzer einstellen, wie oft die Kurse aktualisiert werden.
:::
::::

## Fehlerbehandlung und Hinweise

Das Modul `x coin` bemüht sich, verschiedene Fehlersituationen abzufangen, und gibt verständliche Hinweise aus. Beispielsweise erscheinen bei Netzwerkverbindungsfehlern oder Fehlern bei API-Anfragen entsprechende Meldungen.


## Weitere Informationen

Besuche unsere Homepage für weitere Informationen: [https://x-cmd.com](https://x-cmd.com)


Ich hoffe, dass dieser kurze Überblick dir den schnellen Einstieg in das Modul `x coin` erleichtert. Wenn du Fragen oder Anregungen hast, melde dich jederzeit bei uns.
