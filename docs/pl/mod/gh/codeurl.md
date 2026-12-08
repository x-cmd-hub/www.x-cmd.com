---
url: /pl/mod/gh/codeurl.md
---
# x gh codeurl

Pobierz adres URL źródła GitHub

## Przykłady

Pobierz surowy URL pliku README.md dla domyślnej gałęzi repozytorium x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Pobierz surowy URL pliku LICENSE/LICENSE.txt w gałęzi X repozytorium x-cmd/x-cmd

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Pobierz surowy URL artykułu wiki GitHub-Actions repozytorium koalaman/shellcheck

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Użycie

```sh
x gh codeurl <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Adres zasobu zaczynający się od https://github.com |
