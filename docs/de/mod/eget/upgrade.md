---
url: /de/mod/eget/upgrade.md
---
# x eget upgrade

use-installierte Binärdateien auf die neueste Release aktualisieren (Snap-Cache bedeutet, dass wiederholtes 'use' nicht automatisch aktualisiert)


::: tip `x eget use <name>` überprüft NICHT automatisch auf Upgrades — nach der ersten Installation trifft jeder wiederholte Aufruf immer den Snap-Cache, ohne Netzwerk.
Um die neueste Release zu erhalten, musst du explizit `x eget upgrade` ausführen.

Ein reines `x eget upgrade` (ohne Argumente, ohne --all) meldet einen Fehler, um Fehlbedienungen zu vermeiden — gib entweder einen Namen oder --all an.

`update` ist ein Alias für `upgrade` (eget hat keinen Paketindex, daher sind beide synonym).
:::


## Beispiele

Alle aktualisierbaren Binärdateien vormerken (keine Änderungen am Dateisystem)

```sh
x eget upgrade --dry-run --all
```

Jede von use verfolgte Binärdatei aktualisieren

```sh
x eget upgrade --all
```

Nur Einträge aktualisieren, die nach binname oder owner/repo übereinstimmen

```sh
x eget upgrade fzf
```

## Verwendung

```sh
x eget upgrade [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name oder owner/repo (exakte Übereinstimmung beim binname, sonst Teilstring-Übereinstimmung bei owner/repo) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Jede von use verfolgte Binärdatei aktualisieren |
| `--dry-run` | Nur den Vergleich aktuell→neueste ausgeben; keine Dateien herunterladen oder ersetzen |
