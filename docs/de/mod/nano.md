---
url: /de/mod/nano.md
---
# x nano

Verpackt den nano-Editor mit automatischer bedarfsgängiger Installation. Auf macOS wird bei Erkennung des System-pico (das sich als nano tarnt) automatisch auf das vollständigere GNU nano umgeschaltet. Unterstützt alle nativen nano-Befehlszeilenargumente.


::: tip Um den Cursor in einer Datei auf eine bestimmte Zeile zu setzen, geben Sie die Zeilennummer mit einem
'+' vor dem Dateinamen an. Die Spaltennummer kann nach einem Komma hinzugefügt werden.

Wenn der Dateiname '-' ist, liest nano die Daten von der Standardeingabe.
:::

::: tip Auf macOS ist das System-"nano" in Wirklichkeit pico, das keine nanorc-Konfigurationsdateien
laden kann. Dieser Befehl erkennt pico automatisch und lädt GNU nano zur direkten Nutzung,

ohne das System zu beeinträchtigen.
:::


## Beispiele

myfile.txt mit nano bearbeiten

```sh
x nano myfile.txt
```

Datei öffnen und Cursor in Zeile 10 setzen

```sh
x nano +10 myfile.txt
```

Datei öffnen und Cursor in Zeile 10, Spalte 5 setzen

```sh
x nano +10,5 myfile.txt
```

Menü mit nano-Dokumentation und Ressourcenlinks öffnen

```sh
x nano --open
```

## Verwendung

```sh
x nano <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert den Befehl `nano` und seine Optionen |
