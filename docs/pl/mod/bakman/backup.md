---
url: /pl/mod/bakman/backup.md
---
# x bakman backup

Utwórz kopię zapasową pliku(ów) ze znacznikiem czasu

## Przykłady

Przykład: wykonaj kopię zapasową pojedynczego pliku

```sh
x bakman backup /path/to/config.json
```

Przykład: wykonaj zbiorczą kopię zapasową wielu plików konfiguracyjnych

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Użycie

```sh
x bakman backup <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka(ki) pliku(ów) do wykonania kopii zapasowej (obsługiwane wiele) |
