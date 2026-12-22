---
url: /pl/mod/gtb/cookbook-1.md
---

# x gtb - Wyszukiwanie i przeglądanie e-booków z Project Gutenberg

Moduł `x gtb` daje wygodny interfejs wiersza poleceń do wyszukiwania i przeglądania e-booków w Project Gutenberg. Project Gutenberg to duża biblioteka cyfrowa zawierająca obszerny zbiór książek z domeny publicznej.

## Wyszukiwanie książek

Do wyszukiwania książek spełniających określone kryteria możesz użyć polecenia `search` albo `s`.

```bash
x gtb search [keyword]
```

Na przykład, aby znaleźć książki zawierające „Dumas”:

```bash
x gtb search Dumas
```

Parametr `--csv` pozwala wypisać wyniki w formacie CSV, a parametr `--app` — obejrzeć je w interaktywnym interfejsie:

```bash
x gtb search --csv Dumas  # wyjście w formacie CSV
x gtb search --app Dumas  # widok w interaktywnym interfejsie
```

## Przeglądanie metadanych książki

Polecenie `meta` pozwala zobaczyć miejsce przechowywania danych książek oraz wypisać wszystkie książki:

```bash
x gtb meta
```

Podpolecenie `which` pokazuje miejsce przechowywania danych książek:

```bash
x gtb meta which
```

Podobnie podpolecenie `ls` wypisuje wszystkie książki i obsługuje parametry `--csv` oraz `--app`:

```bash
x gtb meta ls  # Wypisz wszystkie książki
x gtb meta ls --csv # wyjście w formacie CSV
x gtb meta ls --app # widok w interaktywnym interfejsie
```

## Wyszukiwanie za pomocą DuckDuckGo

Polecenie `x gtb : [keyword]` używa DuckDuckGo, aby wyszukać powiązane informacje w witrynie Project Gutenberg:

```bash
x gtb : dumas  # Szukaj "dumas" w DuckDuckGo
```

## Pobieranie treści książki

Polecenie `txt` pobiera oryginalną treść tekstową wskazanej książki:

```bash
x gtb txt [book_id]
```

Na przykład, aby pobrać treść książki o identyfikatorze 100:

```bash
x gtb txt 100
```

## Interaktywne przeglądanie książek

Polecenie `show` pozwala przeglądać treść książki w trybie interaktywnym:

```bash
x gtb show [book_id]
```

Na przykład, aby interaktywnie przeglądać książkę o identyfikatorze 100:

```bash
x gtb show 100
```

## Otwieranie książki w przeglądarce

Polecenie `open` otwiera książkę w domyślnej przeglądarce i obsługuje trzy formaty: EPUB, tekst oraz metadane:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

Na przykład, aby otworzyć wersję EPUB książki o identyfikatorze 100 w domyślnej przeglądarce:

```bash
x gtb open 100 --pub
```

## Szybki start

Oto kilka typowych przykładów użycia poleceń `x gtb`:

::::ul
:::li `x gtb`
Wypisz wszystkie książki
:::

:::li `x gtb search Dumas`
Wyszukaj książki zawierające „Dumas”
:::

:::li `x gtb : dumas`
Szukaj „dumas” za pomocą DuckDuckGo
:::

:::li `x gtb show 100`
Pobierz szczegółowe informacje o książce o identyfikatorze 100
:::
::::

::: tip
Więcej przykładów użycia poleceń znajdziesz w oficjalnej dokumentacji.
:::

Więcej informacji znajdziesz na stronie [https://x-cmd.com](https://x-cmd.com)
