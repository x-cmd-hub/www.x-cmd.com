---
url: /pl/mod/pkgx.md
---
# x pkgx

pkgx to niezależny, lekki uniwersalny runner narzędzi, który pomaga programistom bezpośrednio pobierać i uruchamiać dowolne narzędzie open source, bez konieczności wcześniejszej instalacji lub konfiguracji.

Ma na celu rozwiązanie problemów „wersjonowania" i „natychmiastowej dostępności" w środowisku programistycznym; jego oficjalna strona to https://pkgx.dev/

## Przykłady

Użyj aplikacji interaktywnej, aby przeszukać wszystkie dostępne pakiety, odpowiednik `x pkgx ls`

```sh
x pkgx
```

Korzystaj z oprogramowania bun bez instalowania lub rejestrowania go w systemie i bez modyfikowania PATH

```sh
x pkgx bun --eval 'console.log("hello world")'
```

Dodaj fzf do bieżącego środowiska wykonawczego, aby polecenie fzf można było uruchomić bezpośrednio

```sh
eval "$(x pkgx +fzf)"
```

Równoważne poleceniu 'pkgx --help'

```sh
x pkgx -- --help
```

## Użycie

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podpolecenia lub opcje `pkgx` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkgx --install](/pl/mod/pkgx/--install.md) | Zainstaluj określoną wersję pkgx |
| [x pkgx --uninstall](/pl/mod/pkgx/--uninstall.md) | Odinstaluj pkgx |
| [x pkgx --activate](/pl/mod/pkgx/--activate.md) | Aktywuj pkgx |
| [x pkgx --deactivate](/pl/mod/pkgx/--deactivate.md) | Dezaktywuj pkgx |
| [x pkgx --upgrade](/pl/mod/pkgx/--upgrade.md) | Zaktualizuj pkgx do najnowszej wersji. |
| [x pkgx ddgo](/pl/mod/pkgx/ddgo.md) | Przeszukaj witrynę docs.pkgx.sh w poszukiwaniu wskazanej treści |
| [x pkgx ls](/pl/mod/pkgx/ls.md) | Wypisz pakiety obsługiwane przez pkgx |
| [x pkgx --](/pl/mod/pkgx/--.md) | Uruchom polecenie pkgx bezpośrednio |
