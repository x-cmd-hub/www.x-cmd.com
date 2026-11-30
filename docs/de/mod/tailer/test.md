---
url: /de/mod/tailer/test.md
---
# x tailer test

Durchsatz- und Latenzleistung von tailer testen

## Beispiele

Beispiel: Standardtest mit 10000 Nachrichten

```sh
x tailer test
```

Beispiel: 50000 Nachrichten testen

```sh
x tailer test --count 50000
```

Beispiel: GC-Schwellenwert auf 20000 Nachrichten setzen

```sh
x tailer test --gc 20000
```

Beispiel: Schreibstapelgröße auf 500 Nachrichten setzen

```sh
x tailer test --batch-size 500
```

Beispiel: /tmp/tailer_test als Testverzeichnis verwenden

```sh
x tailer test --dir /tmp/tailer_test
```

Beispiel: Sender in einem Docker-Container ausführen

```sh
x tailer test --docker
```

Beispiel: Mit Image bash:3 testen

```sh
x tailer test --docker --docker-image bash:3
```

Beispiel: Mit Image bash:3 und bash-Shell testen

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Verwendung

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--count` |  | Anzahl der zu sendenden Nachrichten, Standardwert 10000 |
| `--dir` |  | Pfad zum Testverzeichnis, Standardwert ./.tmp |
| `--batch-size` |  | Stapelgröße beim Schreiben in die Latenzdatei, Standardwert 1000 |
| `--gc` |  | GC-Schwelle der Warteschlange, Warteschlangendatei wird nach so vielen verarbeiteten Nachrichten rotiert, Standardwert 10000 |
| `--docker-image` |  | Name des Docker-Images, Standardwert ubuntu |
| `--docker-shell` |  | Im Docker-Container zu verwendende Shell, Standardwert bash |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--docker` | Sender in einem Docker-Container ausführen |
