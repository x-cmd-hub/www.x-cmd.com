---
url: /de/mod/coin.md
---
# x coin

Die 100 Kryptowährungen mit der höchsten Marktkapitalisierung über die öffentliche CoinPaprika-API anzeigen


::: tip Die Marktdaten stammen aus der öffentlichen CoinPaprika-API (kein API-Schlüssel erforderlich).
Ergebnisse werden 60 Sekunden zwischengespeichert und liegen damit deutlich innerhalb des Limits der kostenlosen Stufe.
:::


## Beispiele

Beispiel: Die 100 Kryptowährungen mit der höchsten Marktkapitalisierung anzeigen

```sh
x coin
```

Beispiel: Marktdaten in der interaktiven App anzeigen

```sh
x coin --app
```

Beispiel: Marktdaten im CSV-Format ausgeben

```sh
x coin --csv
```

Beispiel: Marktdaten im JSON-Format ausgeben

```sh
x coin --json
```
## Einführung



Das coin-Modul ist ein CoinCap-CLI-Modul, das vom x-cmd-Team auf Basis der CoinCap-API mit Shell und AWK gekapselt wurde. Es soll Echtzeitinformationen von der CoinCap-Plattform leicht und effizient abrufen.



## Hauptfunktionen
- Als Modul von x-cmd bietet das coin-Modul eine sofort einsatzbereite, vollständige Funktionalität sowie eine freundliche Kommandozeilen-Vervollständigung.
- Das coin-Modul folgt beim Kommandoaufbau der Designphilosophie der x-cmd-CLI und bleibt damit konsistent zu den anderen x-cmd-CLIs.
- Es nutzt das TUI-System von x-cmd und bietet so eine einheitliche, leicht zu bedienende Kommandozeilen-Oberfläche.
- Zusammen mit dem jo-Modul von x-cmd werden die zurückgegebenen Informationen gefiltert und verknüpft und anschließend in einer besser lesbaren Form dargestellt, was die Nutzung angenehmer macht.

## Verwendung

```sh
x coin
```