---
url: /pl/mod/install/--best.md
---
# x install --best

Automatycznie wybierz najlepszą metodę instalacji według priorytetu

## Przykłady

Automatycznie wybierz najlepszą metodę instalacji bun

```sh
x install --best bun
```

Wypisz najlepsze polecenie instalacji bun bez wykonywania

```sh
x install --best --printcmd bun
```

Zainstaluj bun, preferując brew, z xpkg jako alternatywą

```sh
x install --best --priority brew,xpkg bun
```

Instalacja wsadowa najlepszą metodą

```sh
x install --best bun vim
```

## Użycie

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa(y) oprogramowania do instalacji |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | Lista priorytetów narzędzi oddzielona przecinkami (np. brew,apt,uv) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--printcmd`, `--dry-run` | Wypisz najlepsze polecenie instalacji bez wykonywania |
