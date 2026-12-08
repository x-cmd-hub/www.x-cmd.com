---
url: /pl/mod/keyring/cls.md
---
# x keyring cls

Wypisanie iCloud Keychain (tylko macOS)


::: tip
Parsuje wyjście `security dump-keychain` (domyślna lista wyszukiwania obejmuje iCloud) i filtruje tak samo jak `ls`. Domyślnie bieżąca przestrzeń nazw; `-a` wypisuje wszystko.
:::


## Użycie

```sh
x keyring cls [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | opcjonalny filtr po service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-keyring, współdzielona między urządzeniami Apple) |
| `-a`, `--all` | wypisz wszystkie przestrzenie nazw |
