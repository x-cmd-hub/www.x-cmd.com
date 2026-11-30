---
url: /de/mod/keyring/cset.md
---
# x keyring cset

iCloud-Keychain-Set (nur macOS) — mit Apple-Geräten synchronisiert


::: tip
Erfordert, dass iCloud Keychain in den Systemeinstellungen aktiviert ist. Unter Linux / Windows beendet sich `x keyring cset` sofort mit Code 64.
:::


## Verwendung

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |
| `#2` | password (weglassen, um von stdin / tty-Prompt zu lesen) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-keyring, zwischen Apple-Geräten geteilt) |
