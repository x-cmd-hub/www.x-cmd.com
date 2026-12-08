---
url: /pl/mod/yq.md
---
# x yq

yq (YAML Query) to lekki procesor dla YAML, JSON i XML, używany głównie do odpytywania i wyodrębniania danych YAML.

`x yq` to moduł rozszerzeń oparty na poleceniu yq, zaprojektowany w celu poprawy wygody pracy z yq. Konkretne ulepszenia są następujące:
1. Uproszczona instalacja polecenia yq: jeśli w bieżącym środowisku nie znaleziono yq, `x yq` pobierze i zainstaluje yq za pośrednictwem systemu pakietów x-cmd w sposób nienaruszający środowiska użytkownika.
2. Udostępnia polecenie `repl`: daje interaktywną metodę odczytywania i przeglądania danych YAML za pomocą fzf.

## Przykłady

Włącz tryb interaktywny, aby przetwarzać wyniki polecenia `x ascii --yml`

```sh
x ascii --yml | x yq r
```

Włącz tryb interaktywny, aby przetwarzać test.yml

```sh
x yq r test.yml
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x yq repl](/pl/mod/yq/repl.md) | Odczyt i przeglądanie danych YAML za pomocą interaktywnej przeglądarki YAML |
| [x yq --cmd](/pl/mod/yq/--cmd.md) | Bezpośrednie uruchomienie polecenia yq |
