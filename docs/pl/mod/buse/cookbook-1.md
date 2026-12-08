---
url: /pl/mod/buse/cookbook-1.md
---

# Sterowanie przeglądarką językiem naturalnym

`x buse` to rozbudowany moduł dla projektu [browser-use](https://github.com/browser-use/browser-use). Łącząc AI z wierszem poleceń, pozwala **prowadzić przeglądarkę i wykonywać zadania jednym poleceniem w języku naturalnym**, takim jak otwieranie stron, wyszukiwanie treści, robienie zrzutów ekranu, wypełnianie formularzy, a nawet nawigowanie i klikanie przycisków.

::: tip
Przy pierwszym użyciu zalecamy uruchomienie `x buse --init`, aby skonfigurować domyślny model i opcje
:::

## Wymagania wstępne

Przed użyciem `x buse` upewnij się, że spełnione są te podstawowe wymagania:

::::ul
:::li Zainstaluj `browser-use` i jego zależności
W tym Pythona, przeglądarkę Chrome z playwright i nie tylko. Jeśli `browser-use` nie jest dostępne lokalnie, `x buse` zainstaluje je automatycznie.
:::

:::li Miej klucz API modelu AI
Przynajmniej jeden działający klucz API modelu AI (na przykład OpenAI, Gemini, Grok, DeepSeek).
:::
::::

## Podstawowe użycie

### Uruchomienie konsoli interaktywnej

```bash
x buse
```

Wchodzisz do interaktywnego interfejsu TUI, w którym wpisujesz polecenia w języku naturalnym, aby sterować przeglądarką, na przykład „Otwórz oficjalną stronę OpenAI i zrób zrzut ekranu". Polecenie zostanie przeanalizowane przez model AI, a Chrome zostanie poprowadzony przez CDP, aby wykonać kliknięcia, zrzuty ekranu i inne akcje.

### Inicjalizacja konfiguracji przez `--init`

Przy pierwszym użyciu zalecamy wykonanie:

```bash
x buse --init
```

To polecenie poprowadzi Cię przez konfigurację domyślnego modelu, trybu headless i trybu MCP. Po konfiguracji zapisuje ustawienia w systemie konfiguracji x-cmd na późniejsze użycie.

### Uruchamianie zadań z wybranym modelem AI

```bash
x buse --model gpt-4o
```

Jeśli model nie jest wskazany jawnie, system odczytuje konfigurację modelu z ustawień albo domyślnie używa `gemini-2.0-flash`.

Przez `--model` możesz też przekazać inne nazwy modeli (pod warunkiem skonfigurowania odpowiedniego klucza API):

::::ul
:::li `gpt-4o`
Model OpenAI
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Model Google
:::

:::li `deepseek-coder`
Model DeepSeek
:::
::::

## Uruchamianie pojedynczych zadań (tryb prompt)

Możesz pominąć interfejs interaktywny i wpisać polecenie zadania wprost w wierszu poleceń:

```bash
x buse -p "Przeszukaj 'użycie dekoratorów Pythona' i zrób zrzut ekranu pierwszej strony wyników"
```

Spowoduje to automatycznie:

::::ol
:::li Uruchomienie przeglądarki
:::

:::li Wykonanie wyszukiwania
:::

:::li Znalezienie wyników i zrobienie zrzutu ekranu
:::

:::li Zapisanie pliku do katalogu lokalnego
:::
::::

## Funkcje zaawansowane

### Uruchamianie przeglądarki w trybie headless

Użyj trybu headless przeglądarki:

```bash
x buse --headless
```

::: tip
Tryb headless nadaje się do zadań automatyzacji, środowisk CI oraz wykonywania skryptów serwerowych
:::

### Tryb MCP dla integracji systemowej

Tryb MCP (Machine Command Protocol) udostępnia interfejs JSON-RPC przez standardowe wejście/wyjście (stdin/stdout).

Dzięki temu `x buse` można osadzić w większych systemach, takich jak:

::::ul
:::li Integracja z usługami backendowymi
:::

:::li Dostęp do paneli sterowania w przeglądarce
:::

:::li Osadzenie we wtyczkach VS Code lub frontendach GUI
:::
::::

Uruchomienie trybu MCP:

```bash
x buse --mcp
```

Z stdin możesz wysyłać standardowe żądania JSON-RPC, na przykład:

```json
{
  "method": "run",
  "params": {
    "prompt": "Otwórz GitHub i zrób zrzut ekranu"
  }
}
```

### Własne parametry przeglądarki

Możesz dostosować rozmiar okna przeglądarki, katalog profilu użytkownika i inne opcje:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

Możesz też połączyć się z już działającą instancją Chrome (wymaga włączenia portu debugowania):

```bash
x buse --cdp-url http://localhost:9222
```

## Łączenie ze skryptami powłoki w celu automatyzacji

Dzięki formatowi `x buse -p` z łatwością osadzisz go w skryptach basha:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Przeszukaj $keyword i zrób zrzut ekranu pierwszego wyniku"
```

Po zapisaniu jako `screenshot.sh` uruchom:

```bash
chmod +x screenshot.sh
./screenshot.sh "ściąga poleceń linux"
```

## Zarządzanie konfiguracją i kluczami API modeli

Klucze API możesz ustawiać osobno dla każdego modelu:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

Podgląd bieżących ustawień:

```bash
x buse --cur
```

Zmiana modelu domyślnego:

```bash
x buse --cfg set model=gpt-4o
```

## Najczęściej zadawane pytania i rozwiązywanie problemów

::::ul
:::li Prompt o brakującym kluczu API?
Upewnij się, czy ustawiłeś zmienną środowiskową `OPENAI_API_KEY` albo skonfigurowałeś klucz przez `x xxx --cfg set apikey`.
:::

:::li Nie można zrobić zrzutu ekranu ani kliknąć?
Może to wynikać z niepełnego wczytania strony albo nieudanego wywołania CDP. Spróbuj uruchomić w trybie nie-headless, aby to obserwować:

```bash
x buse --headless
```
:::
::::
