---
url: /de/mod/pick.md
---
# x pick

Erstellen Sie interaktive, optionsbasierte Auswahllisten im Terminal


::: tip
In der zsh-Umgebung müssen Sie manchmal den Ladebefehl über `___X_CMD_PICK_SHBIN_CODE` angeben
:::


## Beispiele

Erfasst Dateiinformationen und erstellt im Terminal eine interaktive Auswahlliste auf Basis des gezählten Inhalts

```sh
stat `ls | x pick`
```

Listet den Inhalt des Dateiverzeichnisses "$___X_CMD_ROOT_MOD" auf und erstellt im Terminal eine interaktive Auswahlliste auf Basis des aufgelisteten Inhalts

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Erstellt im Terminal eine interaktive Auswahlliste auf Basis der Auflistung, wobei bis zu zwei Einträge ausgewählt werden können. Verwenden Sie die Taste [Tab], um auszuwählen oder die Auswahl aufzuheben

```sh
ls | x pick --limit 2
```

Erstellt im Terminal eine interaktive Auswahlliste, die auf Basis der Spalten des aufgelisteten Inhalts in zwei Spalten dargestellt wird

```sh
ls | x pick --col 2
```

Die Datenliste aus der Variablen ___X_CMD_PICK_DATA abrufen

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Verwendung

```sh
x pick
```