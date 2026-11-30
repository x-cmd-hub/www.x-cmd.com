---
url: /de/mod/epoch/store.md
---
# x epoch store

Epoch-Dateioperationen auf Basis eines Stores (write, read, is, rm); unterstützt Pfadüberschreibungen über --store/--fp


::: info
Pfadauflösung: --fp &lt;path&gt; überschreibt alles; sonst &lt;--store&gt;/&lt;key&gt; mit Standard --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
Schnelle Frischeprüfung einer Store-Datei? Einfach `x epoch store --le 5m <key>` — ohne Unterbefehl wird standardmäßig is verwendet
:::

::: tip
Metadatenzeilen geschrieben (z. B. key=v version=2)? `read` liest nur Zeile 1 (den Epoch); nutze `cat` / `tail -n +2` / `awk` für den Rest
:::

::: tip
Millisekundenpräzision nötig? --real zu write hinzufügen; die Datei wird 1710000000.123; is erkennt den Dezimalpunkt und nutzt automatisch Millisekundenpräzision
:::


## Beispiele

Beispiel: Build-Artefakte mit dem aktuellen Epoch stempeln

```sh
x epoch store write build-artifacts
```

Beispiel: Build-Artefakte sind frisch, wenn sie innerhalb der letzten Stunde gestempelt wurden

```sh
x epoch store is --le 1h build-artifacts
```

Beispiel: Build-Zeitstempel lesen (in Skripten vergleichbar)

```sh
x epoch store read build-artifacts
```

Beispiel: Build-Stempel aufräumen (kein Fehler, wenn er fehlt)

```sh
x epoch store rm build-artifacts
```

Szenario: Paketmetadaten stempeln + 7-Tage-TTL-Prüfung (kompletter Ablauf)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Szenario: Die vollständige Datei (einschließlich Metadatenzeilen) nach dem Schreiben prüfen

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Szenario: Zeitstempel im Benutzer-Cache-Verzeichnis + 1-Tage-TTL-Prüfung

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Aktuellen Epoch in &lt;store&gt;/&lt;key&gt; schreiben (Zeile 1 = epoch, folgende Zeilen = Metadaten) |
| [x epoch store read](#x-epoch-store-read) | &lt;store&gt;/&lt;key&gt; lesen und ausgeben (nur Zeile 1, den Epoch) |
| [x epoch store is](#x-epoch-store-is) | Prüfen, ob &lt;store&gt;/&lt;key&gt; innerhalb einer Dauer ab jetzt liegt (--le und/oder --ge erforderlich) |
| [x epoch store exist](#x-epoch-store-exist) | Prüfen, ob &lt;store&gt;/&lt;key&gt; existiert (über die Store-Auflösung; Exit 0/1, keine Ausgabe) |
| [x epoch store rm](#x-epoch-store-rm) | &lt;store&gt;/&lt;key&gt; entfernen (kein Fehler, wenn die Datei fehlt) |
| [x epoch store which](#x-epoch-store-which) | Den aufgelösten Pfad von &lt;store&gt;/&lt;key&gt; ausgeben (keine Dateioperationen, nur Pfadauflösung) |


### x epoch store write

Aktuellen Epoch in &lt;store&gt;/&lt;key&gt; schreiben (Zeile 1 = epoch, folgende Zeilen = Metadaten)


- **Beispiele**:

Beispiel: Build-Artefakte mit dem aktuellen Epoch stempeln

```sh
x epoch store write build-artifacts
```

Beispiel: im real-Format schreiben (is erkennt automatisch Millisekundenpräzision)

```sh
x epoch store write --real build-artifacts
```

Beispiel: Epoch schreiben und dann Metadatenzeilen anhängen; --fp für das Benutzer-Cache-Verzeichnis verwenden

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Verwendung**:

```sh
x epoch store write [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--real` | Schreibe Sekunden mit Nachkommastellen (z. B. 1710000000.123); is nutzt automatisch Millisekundenpräzision |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben (Standard $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden (überschreibt --store + &lt;key&gt;) |


### x epoch store read

&lt;store&gt;/&lt;key&gt; lesen und ausgeben (nur Zeile 1, den Epoch)


- **Beispiele**:

Beispiel: Zeitstempel der Build-Artefakte lesen

```sh
x epoch store read build-artifacts
```

Beispiel: --fp für einen expliziten Pfad im Benutzer-Cache-Verzeichnis verwenden

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Verwendung**:

```sh
x epoch store read [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden |


### x epoch store is

Prüfen, ob &lt;store&gt;/&lt;key&gt; innerhalb einer Dauer ab jetzt liegt (--le und/oder --ge erforderlich)


- **Beispiele**:

Beispiel: Build-Artefakte sind frisch, wenn sie innerhalb der letzten Stunde gestempelt wurden

```sh
x epoch store is --le 1h build-artifacts
```

Beispiel: Paketmetadaten sind zwischen 1 und 5 Minuten alt

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Beispiel: --fp verwenden, um die 1-Tage-TTL im Benutzer-Cache-Verzeichnis zu prüfen

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Beispiel: Cache existiert, ist aber älter als 1 Stunde — muss neu erzeugt werden

```sh
x epoch store is --ge 1h build-artifacts
```

- **Verwendung**:

```sh
x epoch store is [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Obere Grenze: muss innerhalb dieser Dauer ab jetzt liegen (erforderlich, sofern --ge nicht angegeben ist); --in ist ein Synonym |
| `--ge` &lt;duration&gt; | Untere Grenze: muss mindestens so alt sein (z. B. 1h = mindestens 1 Stunde her) |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden (überschreibt --store + &lt;key&gt;) |


### x epoch store exist

Prüfen, ob &lt;store&gt;/&lt;key&gt; existiert (über die Store-Auflösung; Exit 0/1, keine Ausgabe)


- **Beispiele**:

Beispiel: nur fortfahren, wenn die Cache-Datei existiert

```sh
x epoch store exist build-artifacts
```

Beispiel: Cache existiert und ist älter als 1 Stunde — muss neu erzeugt werden

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Verwendung**:

```sh
x epoch store exist [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden |


### x epoch store rm

&lt;store&gt;/&lt;key&gt; entfernen (kein Fehler, wenn die Datei fehlt)


- **Beispiele**:

Beispiel: Build-Stempel aufräumen (kein Fehler, wenn er fehlt)

```sh
x epoch store rm build-artifacts
```

Beispiel: --fp verwenden, um einen expliziten Pfad im Benutzer-Cache-Verzeichnis zu löschen

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Verwendung**:

```sh
x epoch store rm [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden |


### x epoch store which

Den aufgelösten Pfad von &lt;store&gt;/&lt;key&gt; ausgeben (keine Dateioperationen, nur Pfadauflösung)


- **Beispiele**:

Beispiel: vollständigen Pfad von &lt;store&gt;/build-artifacts ausgeben

```sh
x epoch store which build-artifacts
```

Beispiel: --store verwenden, um den aufgelösten Pfad unter einem eigenen Verzeichnis zu sehen

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Beispiel: --fp gibt lediglich den expliziten Pfad im Benutzer-Cache-Verzeichnis aus

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Verwendung**:

```sh
x epoch store which [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--store` &lt;dir&gt; | Store-Verzeichnis überschreiben |
| `--fp` &lt;path&gt; | Einen expliziten vollständigen Dateipfad verwenden |
