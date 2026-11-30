---
url: /de/mod/keyring/cget_.md
---
# x keyring cget_

Skriptfreundliches cget — iCloud-Keychain-Get in eine Variable; für bytegenaues Round-Trip in Skripten


::: tip
Unterschied zu `cget`: schreibt in eine Shell-Variable statt nach stdout — kein zusätzlicher Zeilenumbruch durch `$()`.
:::


## Verwendung

```sh
x keyring cget_ [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-keyring, zwischen Apple-Geräten geteilt) |
