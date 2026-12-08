---
url: /pl/mod/hub/cc.md
---
# x hub cc

Skompiluj skrypty w chmurze do plików binarnych (obsługuje Go, Gop, Zig), domyślnie pobiera do bieżącego katalogu

## Przykłady

Skompiluj skrypt w chmurze, plik binarny zostanie pobrany do bieżącego katalogu

```sh
x hub cc <file>
```

Skompiluj i wygeneruj do wskazanej ścieżki

```sh
x hub cc -o <output_path> <file>
```

Skompiluj i zainstaluj w ścieżce systemowej

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Użycie

```sh
x hub cc <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku skryptu do skompilowania |
