---
url: /pl/mod/buse.md
---
# x buse

browser-use pozwala użytkownikom sterować przeglądarką za pomocą języka naturalnego dzięki AI, automatycznie zamieniając polecenia użytkownika na działania przeglądarki bez pisania złożonego kodu.

Źródło projektu: https://github.com/browser-use/browser-use


::: tip Potrzebujesz co najmniej jednego prawidłowego klucza API modelu AI (np. OpenAI, Gemini, Grok lub DeepSeek), a klucz musi zostać skonfigurowany przed użyciem. Na przykład:
- Za pomocą poleceń konfiguracyjnych:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- Lub przez ustawienie zmiennych środowiskowych:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Przykłady

Uruchamia interaktywny interfejs terminala, w którym możesz sterować przeglądarką poleceniami w języku naturalnym

```sh
x buse
```

Zainicjuj konfigurację modułu buse za pomocą interaktywnych zapytań

```sh
x buse --init
```

Bezpośrednio wykonaj pojedyncze zadanie bez przechodzenia w tryb interaktywny

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Określ użycie modelu GPT

```sh
x buse --model gpt-5-mini
```

## Użycie

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--model` |  | Model do użycia (np. gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Szerokość okna przeglądarki |
| `--window-height` |  | Wysokość okna przeglądarki |
| `--user-data-dir` |  | Ścieżka do katalogu danych użytkownika Chrome |
| `--profile-directory` |  | Określ, który profil w katalogu danych użytkownika ma być używany |
| `--cdp-url` |  | Połącz się z istniejącą instancją Chrome przez URL CDP |
| `--prompt`, `-p` |  | Wykonaj pojedyncze zadanie za pomocą parametru prompt |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--debug` | Włącz szczegółowe logowanie uruchamiania |
| `--headless` | Uruchom przeglądarkę w trybie bezokienkowym |
| `--mcp` | Uruchom jako serwer MCP (udostępnia JSON RPC przez stdin/stdout) |
| `--version` | Wyświetl wersję browser-use |
| `--install` | Zainstaluj browser-use, przeglądarkę Chromium i wszystkie wymagane zależności systemowe. |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x buse init](/pl/mod/buse/init.md) | Zainicjuj konfigurację modułu buse za pomocą interaktywnych pytań |
| [x buse cfg](/pl/mod/buse/cfg.md) | Zarządzaj plikami konfiguracji i preferencjami modułu buse |
| [x buse cur](/pl/mod/buse/cur.md) | Zarządzaj wartościami domyślnymi bieżącej sesji buse |
