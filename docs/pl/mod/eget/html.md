---
url: /pl/mod/eget/html.md
---
# x eget html

Zeskanuj HTML strony wydań GitHuba, aby uzyskać informacje o wydaniu (gdy API jest ograniczone)


::: tip Gdy api.github.com jest ograniczone (wyczerpany limit 60 req/god bez uwierzytelnienia), ścieżki download / use / snap automatycznie przechodzą na tę ścieżkę scrapowania HTML.
`x eget html <repo>` wywołuje scraper bezpośrednio, z pominięciem API — przydatne, aby sprawdzić, co eget faktycznie widzi przy ograniczeniu.

Odwzorowuje polecenie społeczności `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`, ale kotwiczy owner/repo we wzorcu, aby uniknąć błędnych dopasowań na stronach z wieloma repozytoriami.

Wynikiem jest obiekt JSON o takim samym kształcie `{tag_name, assets[]}` jak w ścieżce API; digest jest pusty, a size wynosi 0 (strona HTML ich nie udostępnia).
:::


## Przykłady

Zeskanuj najnowsze wydanie (bez API)

```sh
x eget html ljh-sh/zhhz
```

Zeskanuj konkretny tag

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Użycie

```sh
x eget html [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Określ tag wersji wydania |
