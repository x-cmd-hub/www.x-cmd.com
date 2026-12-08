---
url: /pl/mod/gg.md
---
# x gg

Przeszukiwanie sieci za pomocą Google Gemini AI. Łączy Google Search z odpowiedziami generowanymi przez AI.

Obsługuje wiele formatów wyjścia (markdown, tekst surowy), cytowania źródeł i wybór modelu.

Domyślnie wyniki są przechowywane w pamięci podręcznej przez 1 godzinę.


::: tip Tryby wyjścia:
--md: format Markdown (domyślnie w TTY)

--raw: zwykły tekst bez formatowania

--source: dołącz adresy źródłowe (domyślnie: tryb równoległy)

--source-detail: dołącz źródło z podglądem treści

--source-raw: dołącz tylko adresy źródłowe

--no-source: bez adresów źródłowych



Modele: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

Dostawcy: gemini (domyślnie), hub
:::


## Przykłady

Przykład: wyszukaj wprowadzenie do x-cmd

```sh
x gg "What is x-cmd?"
```

Przykład: wyszukiwanie bez adresów źródłowych

```sh
x gg --no-source "Who won the euro 2024?"
```

Przykład: uzyskaj odpowiedź w formacie markdown

```sh
x gg --md "Explain quantum computing"
```

Przykład: uzyskaj surowy wynik tekstowy bez formatowania

```sh
x gg --raw "Current bitcoin price"
```

Przykład: wyszukiwanie z adresami źródłowymi

```sh
x gg --source "Latest AI news"
```

Przykład: wyszukiwanie z szczegółową treścią źródeł

```sh
x gg --source-detail "Python tutorial"
```

Przykład: użyj określonego modelu do złożonych pytań

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

Przykład: użyj modelu flash, aby uzyskać szybszą odpowiedź

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

Przykład: ustaw czas pamięci podręcznej na 5 minut

```sh
x gg --cache-time 5m "Weather today"
```

Przykład: ustaw czas pamięci podręcznej na 1 dzień dla stabilnych treści

```sh
x gg --cache-time 1d "Historical facts"
```

Przykład: użyj dostawcy hub do wyszukiwania w firmie

```sh
x gg --provider hub "Enterprise search"
```

Przykład: przekaż tekst do gg przez potok, aby uzyskać wyjaśnienie

```sh
echo "Explain this code" | x gg --md
```

## Użycie

```sh
x gg <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Zapytanie wyszukiwania lub żądana treść |
