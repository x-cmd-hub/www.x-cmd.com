---
url: /pl/mod/bakman/restore.md
---
# x bakman restore

Przywróć plik z kopii zapasowej

## Przykłady

Przykład: przywróć najnowszą wersję

```sh
x bakman restore /path/to/config.json
```

Przykład: przywróć określoną wersję

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Użycie

```sh
x bakman restore <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku do przywrócenia |
| `#2` | Znacznik czasu wersji kopii zapasowej (opcjonalnie, domyślnie najnowsza) |
