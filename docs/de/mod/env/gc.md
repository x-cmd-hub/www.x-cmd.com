---
url: /de/mod/env/gc.md
---
# x env gc

Deinstalliert das angegebene Paket (falls vorhanden), ohne aktive Pakete oder Abhängigkeiten zu beeinträchtigen, und entfernt anschließend verwaiste Pakete, um Speicherplatz freizugeben.

## Beispiele

Interaktive Auswahl des angegebenen pkg-Pakets für die Speicherbereinigung

```sh
x env gc
```

yq, jq entfernen und andere wiederverwendbare Pakete löschen. q

```sh
x env gc yq jq
```

## Verwendung

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--force` | Erzwingung der Ausführung des Recycling-Mechanismus |
