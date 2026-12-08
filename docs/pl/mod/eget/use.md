---
url: /pl/mod/eget/use.md
---
# x eget use

Zainstaluj plik binarny do ~/.local/bin


::: tip
Nie trzeba najpierw użyć snap — pobiera i instaluje automatycznie. Korzysta z pamięci podręcznej snap, jeśli jest dostępna.
:::


## Przykłady

Instaluj po sam nazwie (automatycznie rozwiązuje się do jqlang/jq)

```sh
x eget use jq
```

Instaluj według owner/repo

```sh
x eget use BurntSushi/ripgrep
```

Zainstaluj konkretną wersję

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

Zainstaluj w własnym katalogu

```sh
x eget use --to /usr/local/bin cli/cli
```

Nadpisz istniejący plik binarny

```sh
x eget use --force fzf
```

## Użycie

```sh
x eget use [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--to` |  | Katalog docelowy (domyślnie ~/.local/bin) |
| `-t`, `--tag` |  | Określ tag wersji wydania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--force` | Nadpisz istniejący plik |
