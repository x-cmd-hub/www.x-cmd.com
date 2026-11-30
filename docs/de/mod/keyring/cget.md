---
url: /de/mod/keyring/cget.md
---
# x keyring cget

iCloud-Keychain-Get (nur macOS; `c` = cloud) — umgeht die Login-Keychain und synchronisiert über Apple-Geräte

## Verwendung

```sh
x keyring cget [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-keyring, zwischen Apple-Geräten geteilt) |
