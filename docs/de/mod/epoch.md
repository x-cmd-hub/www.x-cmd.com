---
url: /de/mod/epoch.md
---
# x epoch

Unix-Epoch-Zeitstempel abrufen, berechnen und prüfen; unterstützt Sekunden / Millisekunden / Differenz / Bereich / Datei-Store


::: tip
Skript zeitmessen: `start=$(x epoch ms)` am Anfang, `x epoch minus "$start"` am Ende, -H für das Format 1h30m
:::

::: tip
Token oder Cache läuft bald ab? `x epoch now --le 5m <ts>` für rohe Zeitstempel; `x epoch store is --le 5m <key>` für Store-Dateien
:::

::: tip
Mehrere Skripte teilen sich eine Cache-/Lock-Datei? Nutze den Store: Standard ist $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;, mit --store änderst du das Verzeichnis
:::

::: tip
Unterbefehle mit `_`-Suffix (get_/ms_/real_/real3_/now_/minus_/read_) sind stille Varianten: sie setzen x_ statt zu drucken, damit Skripte weiterarbeiten können
:::


## Beispiele

Beispiel: Aktueller Zeitstempel in Sekunden

```sh
x epoch get
```

Beispiel: Aktueller Zeitstempel mit Millisekunden-Nachkommastellen

```sh
x epoch real
```

Beispiel: Sekunden von diesem Zeitstempel bis jetzt

```sh
x epoch minus 1710000000
```

Beispiel: Build-Artefakte mit dem aktuellen Epoch stempeln

```sh
x epoch store write build-artifacts
```

Szenario: Prüfen, ob ein Token zwischen 10 Minuten und 1 Stunde alt ist (Prüfung auf baldiges Ablaufen)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Szenario: Prüfen, ob ein Zeitstempel im Benutzer-Cache-Verzeichnis innerhalb der letzten 5 Minuten liegt

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Szenario: Paketmetadaten stempeln + 7-Tage-TTL-Prüfung (kompletter Ablauf)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Szenario: Zeitstempel im Benutzer-Cache-Verzeichnis + 1-Tage-TTL-Prüfung

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x epoch get](/de/mod/epoch/get.md) | Aktuellen Unix-Zeitstempel abrufen (ganze Sekunden) |
| [x epoch ms](/de/mod/epoch/ms.md) | Aktuellen Unix-Zeitstempel abrufen (ganze Millisekunden, z. B. 1710000000123) |
| [x epoch real](/de/mod/epoch/real.md) | Aktuellen Unix-Zeitstempel abrufen (Sekunden mit Millisekunden-Nachkommastellen, z. B. 1710000000.123) |
| [x epoch day](/de/mod/epoch/day.md) | Aktuelle ganzzahlige Tagesnummer (epoch/86400, innerhalb desselben Tages stabil) |
| [x epoch river](/de/mod/epoch/river.md) | Ein paar Koordinaten auf dem Fluss der Zeit |
| [x epoch minus](/de/mod/epoch/minus.md) | Zeitstempeldifferenz berechnen, mit optionaler lesbarer Ausgabe |
| [x epoch now](/de/mod/epoch/now.md) | Prüfen, ob ein Zeitstempel innerhalb einer Dauer ab jetzt liegt (--le und/oder --ge erforderlich) |
| [x epoch store](/de/mod/epoch/store.md) | Epoch-Dateioperationen auf Basis eines Stores (write, read, is, rm); unterstützt Pfadüberschreibungen über --store/--fp |
