---
url: /de/mod/jq.md
---
# x jq

jq ist ein leichtgewichtiges JSON-Verarbeitungswerkzeug, das 2012 von Stephen Dolan entwickelt wurde.

`x jq` ist ein Erweiterungsmodul auf Basis des jq-Befehls, das entwickelt wurde, um die Benutzererfahrung mit jq zu verbessern. Die konkreten Erweiterungen sind wie folgt:
1. Vereinfachte Installation des jq-Befehls: Wenn jq in der aktuellen Umgebung nicht gefunden wird, lädt und installiert `x jq` jq über das x-cmd-Paketsystem auf eine Weise, die die Umgebung des Benutzers nicht beeinträchtigt.
2. Bietet den Befehl `repl`: Er stellt eine interaktive Möglichkeit dar, JSON-Daten mithilfe von fzf zu lesen und zu erkunden.

## Beispiele

Beispiel: Das Feld name aus der JSON-Datei extrahieren

```sh
x jq '.name' data.json
```

Beispiel: Über jedes Element im JSON-Array iterieren

```sh
x jq '.items[]' data.json
```

Beispiel: Interaktiven Modus aktivieren, um die Ausgabe von x ascii zu verarbeiten

```sh
x ascii --json | x jq r
```

Beispiel: Interaktiven Modus aktivieren, um test.json zu verarbeiten

```sh
x jq r test.json
```

Beispiel: Ein neues JSON-Objekt erstellen

```sh
x jq -n '{"key":"value"}'
```

Beispiel: Benutzer filtern, die älter als 18 Jahre sind

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x jq open](/de/mod/jq/open.md) | Die Website jqplay.org im Browser öffnen. |
| [x jq repl](/de/mod/jq/repl.md) | JSON-Daten mit einem interaktiven JSON-Viewer lesen und erkunden |
| [x jq --cmd](/de/mod/jq/--cmd.md) | Den jq-Befehl direkt ausführen |
