---
url: /pl/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Jednorazowe proste zadanie AI bez interakcji — po wysłaniu promptu automatycznie uruchamia polecenia, edytuje pliki i kończy działanie


::: tip Wybór między request a job:
- request: jednorazowe pytanie i odpowiedź, np. "explain code", "generate regex"


- job: złożone zadania długoterminowe z automatyczną iteracją, np. "refactor entire module"
:::

::: tip Ostrzeżenie dotyczące bezpieczeństwa i uprawnień:
`x agent request` jest przeznaczony do nienadzorowanego wykonania i włącza uprawnienia automatycznego wykonywania narzędzia AI:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi itd.: odpowiednie tryby yolo / auto-approve



Oznacza to, że AI będzie uruchamiać polecenia, czytać/zapisywać pliki i modyfikować kod **bez pytania o potwierdzenie**.



Zalecane tylko w izolowanych środowiskach, kontenerach, CI lub lokalnych projektach z kopią zapasową.
:::


## Przykłady

Przykład: jednorazowe pytanie i odpowiedź — wyjaśnienie kodu

```sh
x agent request "Explain this code"
```

Przykład: konkretne narzędzie AI + dołączenie pliku kodu do przeglądu

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Przykład: dołączyć wiele plików, aby wygenerować dokumentację API

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Przykład: wygeneruj zawartość i zapisz do pliku (wymuś nadpisanie)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Przykład: poproś o wyjście JSON do analizy skryptami

```sh
x agent request --json "List all exported functions in this module"
```

Przykład: powiąż katalog roboczy, AI może czytać/zapisywać pliki projektu

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Przykład: prosta konwersja, pomiń rozumowanie, aby oszczędzić tokeny

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Przykład: analiza w trybie tylko do odczytu, bez modyfikacji plików i wykonywania poleceń

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Przykład: zezwalaj na odczyt/zapis plików, ale zabraniaj wykonywania poleceń

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Przykład: wejście z potoku + analiza AI

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Użycie

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Treść promptu, obsługuje opis zadań w języku naturalnym |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--harness` |  | Określić narzędzie AI (nadpisuje konfigurację domyślną) |
| `-f`, `--file` |  | Dołączyć plik do promptu; zawartość pliku jest wstrzykiwana do promptu (można użyć wielokrotnie) |
| `-o`, `--output` |  | Zapisać odpowiedź AI do wskazanego pliku; użyć z --overwrite, aby wymusić nadpisanie |
| `--tool` |  | Gruboziarniste ograniczenie tego, co AI może robić. 'all' domyślnie oznacza brak ograniczeń.

Obsługiwane tylko przez harnessy x-chat i claude; inne harnessy ignorują je z ostrzeżeniem.

Dostępne wartości:
- all: brak ograniczeń (domyślnie), zachowuje oryginalne uprawnienia automatycznego wykonywania każdego harnessu
- read-only: tylko odczyt/wyszukiwanie (odczyt plików, grep/glob, wyszukiwarka internetowa); bez modyfikacji plików i wykonywania poleceń
- read-write: read-only + odczyt/zapis plików; bez wykonywania poleceń |
| `--stdout-file` |  | Przechwycić standardowe wyjście wykonania AI do pliku |
| `--stderr-file` |  | Przechwycić wyjście błędów wykonania AI do pliku |
| `--timeout` |  | Limit czasu żądania w sekundach, 0 oznacza brak limitu |
| `--workspace` |  | Powiązać katalog roboczy, włączyć pamięć stanu; AI może tam tworzyć/czytać pliki stanu |
| `--session-desc` |  | Dostosować opis bieżącej sesji |
| `--reference-workspace` |  | Odwołać się do zewnętrznego workspace jako kontekstu tylko do odczytu; katalog zewnętrzny nie jest modyfikowany |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--overwrite` | Wymusić nadpisanie istniejącego pliku wyjściowego (użyć z --output) |
| `--debug` | Wyświetlić surowy JSON i dzienniki zdarzeń do diagnostyki problemów |
| `--json` | Poprosić o wyjście AI w formacie JSON do analizy skryptami |
| `--pipe` | Odczytać zawartość z potoku/standardowego wejścia i dodać do promptu |
| `--new-workspace-session` | Powiązać workspace, ale tworzyć nową sesję dla każdego żądania |
| `--no-thinking` | Pominąć proces rozumowania AI i od razu wyświetlić wynik (oszczędza tokeny) |
