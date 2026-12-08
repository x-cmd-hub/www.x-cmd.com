---
url: /pl/mod/eget/detect-test.md
---
# x eget detect-test

Uruchom algorytm scoringu z szczegółowym wyjściem, bez pobierania

## Przykłady

Pokaż scoring ripgrep w bieżącym systemie

```sh
x eget detect-test burntsushi/ripgrep
```

Pokaż scoring cli/cli na linux/amd64

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Użycie

```sh
x eget detect-test [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Platforma docelowa (domyślnie bieżący system) |
| `-t`, `--tag` |  | Określ tag wersji wydania |
