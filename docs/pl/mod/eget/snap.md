---
url: /pl/mod/eget/snap.md
---
# x eget snap

Pobierz i uruchom natychmiast bez instalacji w PATH; jak npx


::: tip
Pierwsze uruchomienie pobiera i buforuje lokalnie; kolejne uruchomienia nie mają żadnego narzutu sieciowego.
:::

::: tip
--auto-check-update 1d: po 1 dniu automatycznie sprawdzać GitHub Release pod kątem nowych wersji. Minimalny interwał 5m; w razie niepowodzenia taka sama przerwa 5m przed ponowieniem.
:::


## Przykłady

Uruchom ripgrep bezpośrednio

```sh
x eget snap BurntSushi/ripgrep --version
```

Szukaj plików po rozszerzeniu

```sh
x eget snap sharkdp/fd -e py -e js .
```

Uruchom fzf wewnątrz tmux

```sh
x eget snap junegunn/fzf --tmux
```

Codziennie automatycznie sprawdzaj aktualizacje

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

Uruchom konkretną wersję

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

Wymuś sprawdzanie aktualizacji

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Użycie

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--auto-check-update` |  | Okresowo sprawdzaj GitHub Release pod kątem nowych wersji (np. 1d, 1h, 5m, minimum 5m) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--update` | Wymuś sprawdzanie aktualizacji, zignoruj pamięć podręczną |
| `-t`, `--tag` | Określ tag wersji |
| `-s`, `--system` | Określ platformę docelową (np. linux/amd64) |
| `-q`, `--quiet` | Tryb cichy |
