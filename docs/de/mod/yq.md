---
url: /de/mod/yq.md
---
# x yq

yq (YAML Query) ist ein leichtgewichtiger Prozessor für YAML, JSON und XML, der hauptsächlich zum Abfragen und Extrahieren von YAML-Daten verwendet wird.

`x yq` ist ein Erweiterungsmodul auf Basis des yq-Befehls, das entwickelt wurde, um die Nutzung von yq zu verbessern. Die konkreten Erweiterungen sind wie folgt:
1. Vereinfachte Installation des yq-Befehls: Wenn yq in der aktuellen Umgebung nicht gefunden wird, lädt und installiert `x yq` yq über das x-cmd-pkg-System auf eine Weise, die die Umgebung des Benutzers nicht beeinträchtigt.
2. Bietet den Befehl `repl`: Er stellt eine interaktive Möglichkeit bereit, YAML-Daten mithilfe von fzf zu lesen und zu erkunden.

## Beispiele

Den interaktiven Modus aktivieren, um die Ergebnisse des Befehls `x ascii --yml` zu verarbeiten

```sh
x ascii --yml | x yq r
```

Den interaktiven Modus aktivieren, um test.yml zu verarbeiten

```sh
x yq r test.yml
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x yq repl](/de/mod/yq/repl.md) | YAML-Daten mit einem interaktiven YAML-Viewer lesen und erkunden |
| [x yq --cmd](/de/mod/yq/--cmd.md) | Den Befehl yq direkt ausführen |
