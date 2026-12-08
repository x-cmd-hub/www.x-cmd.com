---
url: /pl/mod/keyring/cget.md
---
# x keyring cget

Odczyt z iCloud Keychain (tylko macOS; `c` = cloud) — omija pęku kluczy logowania i synchronizuje się między urządzeniami Apple

## Użycie

```sh
x keyring cget [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-keyring, współdzielona między urządzeniami Apple) |
