---
url: /pl/mod/jq.md
---
# x jq

jq to lekkie narzędzie do przetwarzania JSON, opracowane przez Stephena Dolana w 2012 roku.

`x jq` to moduł rozszerzający oparty na poleceniu jq, zaprojektowany w celu poprawy doświadczenia użytkownika z jq. Konkretne ulepszenia są następujące:
1. Uproszczona instalacja polecenia jq: jeśli jq nie zostanie znalezione w bieżącym środowisku, `x jq` pobierze i zainstaluje jq za pośrednictwem systemu pakietów x-cmd w sposób, który nie wpływa na środowisko użytkownika.
2. Zapewnia polecenie `repl`: oferuje interaktywny sposób odczytywania i przeglądania danych JSON za pomocą fzf.

## Przykłady

Przykład: Wyodrębnij pole name z pliku JSON

```sh
x jq '.name' data.json
```

Przykład: Przejdź każdy element tablicy JSON

```sh
x jq '.items[]' data.json
```

Przykład: Włącz tryb interaktywny, aby przetwarzać wyjście x ascii

```sh
x ascii --json | x jq r
```

Przykład: Włącz tryb interaktywny, aby przetwarzać test.json

```sh
x jq r test.json
```

Przykład: Utwórz nowy obiekt JSON

```sh
x jq -n '{"key":"value"}'
```

Przykład: Filtruj użytkowników w wieku powyżej 18 lat

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x jq open](/pl/mod/jq/open.md) | Otwórz stronę jqplay.org w przeglądarce. |
| [x jq repl](/pl/mod/jq/repl.md) | Odczytuj i przeglądaj dane JSON za pomocą interaktywnej przeglądarki JSON |
| [x jq --cmd](/pl/mod/jq/--cmd.md) | Uruchom polecenie jq bezpośrednio |
