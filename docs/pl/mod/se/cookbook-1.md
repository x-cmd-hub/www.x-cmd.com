---
url: /pl/mod/se/cookbook-1.md
---

# x se - narzędzie do wyszukiwania w Stack Exchange

Moduł `x se` to potężne narzędzie wiersza poleceń do sprawnego przeszukiwania i przeglądania pytań i odpowiedzi w sieci Stack Exchange. Obsługuje kilka metod wyszukiwania i udostępnia różne formaty wyjścia, dzięki czemu użytkownicy łatwo znajdą potrzebne informacje.

## Konfiguracja początkowa (nie wymaga konfiguracji)

Moduł `x se` można używać bezpośrednio, bez żadnej konfiguracji początkowej.

## Wyszukiwanie pytań

Użyj polecenia `search` lub `s`, aby wyszukać pytania pasujące do określonych kryteriów.

```bash
x se search "how to use jq"
```

To polecenie wyszukuje w sieci Stack Exchange pytania zawierające "how to use jq".

Możesz użyć parametru `-j` lub `--json` dla wyjścia w formacie JSON, parametru `-c` lub `--csv` dla wyjścia w formacie CSV oraz parametru `--app`, aby zobaczyć wyniki w interfejsie interaktywnym.

```bash
x se search -j "how to use jq"  # Wyjście JSON
x se search -c "how to use jq"  # Wyjście CSV
x se search --app "how to use jq" # Interfejs interaktywny
```

## Wyszukiwanie w konkretnej witrynie

Możesz wskazać, w której witrynie Stack Exchange szukać, dopisując skrót witryny po poleceniu wyszukiwania. Na przykład, aby wyszukać "how to use jq" na Ask Ubuntu:

```bash
x se :au search "how to use jq"
```

Aby zobaczyć wszystkie obsługiwane skróty witryn, użyj polecenia `x se site ls`. Możesz też użyć `x se site domain <abbreviation>`, aby zobaczyć pełną nazwę domeny dla danego skrótu.

## Pobieranie odpowiedzi na pytanie

Użyj polecenia `question` lub `q`, aby pobrać odpowiedzi na wskazane pytanie. Musisz podać identyfikator pytania.

```bash
x se question 75261408
```

To polecenie pobiera odpowiedź na pytanie o identyfikatorze 75261408. Podobnie możesz użyć parametrów `-j`, `-c`, `--app`, aby sterować formatem wyjścia i sposobem oglądania. Parametr `--showall` pozwala wyświetlić wszystkie odpowiedzi na pytanie, a nie tylko tę zaakceptowaną.

```bash
x se question --app 75261408 # Interaktywny podgląd odpowiedzi
x se question --showall 75261408 # Zobacz wszystkie odpowiedzi
```

## Pobieranie wskazanej odpowiedzi

Użyj polecenia `answer` lub `a`, aby pobrać szczegółowe informacje o wskazanej odpowiedzi. Musisz podać identyfikator odpowiedzi.

```bash
x se answer <answer_id>
```

## Wyszukiwanie przez DuckDuckGo

Polecenie `x se ddgo` pozwala użyć DuckDuckGo do przeszukiwania witryn Stack Exchange. Musisz podać skrót witryny i treść wyszukiwania.

```bash
x se ddgo :stackoverflow "how to use python"
```

To polecenie używa DuckDuckGo do wyszukania "how to use python" na Stack Overflow.

::: tip
x se obsługuje kilka formatów wyjścia, w tym JSON, CSV i interfejs interaktywny
:::

## Podsumowanie

Moduł `x se` udostępnia prosty i łatwy w użyciu interfejs wiersza poleceń do sprawnego przeszukiwania i przeglądania sieci Stack Exchange. Dzięki elastycznym opcjom wyszukiwania i różnym formatom wyjścia potrafi zaspokoić potrzeby różnych użytkowników. Odwiedź [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se), aby dowiedzieć się więcej.
