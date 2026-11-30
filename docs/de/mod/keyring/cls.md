---
url: /de/mod/keyring/cls.md
---
# x keyring cls

iCloud-Keychain-Auflistung (nur macOS)


::: tip
Parst die Ausgabe von `security dump-keychain` (die Standardsuchliste enthält iCloud) und filtert wie `ls`. Standardmäßig der aktuelle namespace; `-a` zeigt alle.
:::


## Verwendung

```sh
x keyring cls [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | optionaler service-Filter |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-keyring, zwischen Apple-Geräten geteilt) |
| `-a`, `--all` | alle Namespaces auflisten |
