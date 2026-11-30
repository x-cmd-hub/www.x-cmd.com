---
url: /de/mod/keyring/get.md
---
# x keyring get

Ein bereits gespeichertes Passwort aus dem Keychain holen

## Beispiele

namespace-Standard ist x-cmd-&lt;UID&gt;; mit --ns lassen sich Einträge eines anderen namespace lesen

```sh
x keyring get --ns alice github
```

## Verwendung

```sh
x keyring get [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | service-Name |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--ns`, `--namespace` | namespace-Name (Standard x-cmd-&lt;UID&gt;) |
