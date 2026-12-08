---
url: /pl/mod/keyring/cset.md
---
# x keyring cset

Zapis do iCloud Keychain (tylko macOS) — synchronizuje się z urządzeniami Apple


::: tip
Wymaga włączonej usługi iCloud Keychain w ustawieniach systemu. W Linuksie / Windows `x keyring cset` natychmiast kończy się kodem 64.
:::


## Użycie

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |
| `#2` | password (pomiń, aby czytać ze stdin / z monitu tty) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-keyring, współdzielona między urządzeniami Apple) |
