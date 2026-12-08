---
url: /pl/mod/eget/download.md
---
# x eget download

Pobierz i zainstaluj plik binarny — domyślne zachowanie; podpolecenie można pominąć (`x eget <repo>`)

## Przykłady

Pobierz domyślny plik binarny do bieżącego katalogu

```sh
x eget BurntSushi/ripgrep
```

Pobierz do wskazanego katalogu

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Pobierz konkretną wersję

```sh
x eget --tag v2.42.1 cli/cli
```

Pobieranie międzyplatformowe

```sh
x eget --system linux/amd64 cli/cli
```

Tylko pobierz, pomiń rozpakowywanie

```sh
x eget --download-only cli/cli
```

## Użycie

```sh
x eget download [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--to` |  | Katalog instalacji (domyślnie: bieżący katalog) |
| `-t`, `--tag` |  | Określ tag wersji |
| `-s`, `--system` |  | Określ platformę docelową (np. linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Próg zastoju (bajty/s); poniżej tej wartości przez N sekund przerwij i ponów przez lustro (domyślnie 50000) |
| `--speed-time` |  | Liczba sekund trwale niskiej prędkości przed przełączeniem na lustro (domyślnie 5) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--download-only` | Pobierz tylko archiwum do tmp, bez rozpakowywania |
| `--source` | Pobierz archiwum źródeł zamiast wstępnie skompilowanego pliku binarnego |
| `--pre-release` | Zezwól na wersje wstępne |
| `--forge` | Określ forge (github / gitlab / codeberg) |
| `-q`, `--quiet` | Tryb cichy |
| `--no-verify` | Pomiń weryfikację SHA-256 |
| `--no-mirror` | Wyłącz hostowanie eget; pobieraj bezpośrednio przez cały czas |
