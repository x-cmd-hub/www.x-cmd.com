---
url: /de/mod/keyring/get_.md
---
# x keyring get_

Skriptfreundliches get — schreibt in eine Variable; für bytegenaues Round-Trip in Skripten


::: tip
Unterschied zu `get`: schreibt in eine Shell-Variable statt nach stdout — kein zusätzlicher Zeilenumbruch durch `$()`, praktisch, wenn der Wert bytegenau gespeichert oder weiterverarbeitet werden muss.
:::


## Beispiele

Passwort in $x_ der aktuellen Shell erfassen, um es weiter zu verarbeiten

```sh
x keyring get_ github
```

## Verwendung

```sh
x keyring get_ [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-&lt;UID&gt;) |
