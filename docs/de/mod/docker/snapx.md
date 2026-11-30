---
url: /de/mod/docker/snapx.md
---
# x docker snapx

Interaktiv in einen angegebenen Container wechseln und einen Befehl ausführen.

## Beispiele

Eine interaktive Shell im Container xal-jq starten.

```sh
x docker snapx --name xal-jq
```

## Verwendung

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der im Container auszuführende Befehl (z. B. sh, bash). |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Den Namen des Containers angeben, in den gewechselt werden soll. |
| `--env`, `-e` |  | Umgebungsvariablen im Format KEY=VALUE festlegen, die an den Container übergeben werden. |
| `--ws` |  | Den Pfad des Arbeitsbereichs angeben, der vom Host in den Container eingehängt wird. |
| `--user` |  | Den Benutzer festlegen, unter dem der Befehl im Container ausgeführt wird (z. B. root, nobody). |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--pwd` | Das Arbeitsverzeichnis innerhalb des Containers festlegen. Standardmäßig wird der aktuelle Pfad übernommen. |
| `--root`, `-r` | Den Befehl im Container als root ausführen. Entspricht `--user root`. |
