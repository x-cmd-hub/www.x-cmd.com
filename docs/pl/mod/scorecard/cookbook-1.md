---
url: /pl/mod/scorecard/cookbook-1.md
---

# x scorecard - ocena bezpieczeństwa OpenSSF Scorecard

OpenSSF Scorecard to projekt rozwijany przez Open Source Security Foundation (OpenSSF), który automatyzuje ocenę bezpieczeństwa projektów open source i zgodności z najlepszymi praktykami. Moduł `x scorecard` opakowuje usługę API scorecard.dev w prostsze polecenia, dzięki czemu deweloperzy i użytkownicy łatwiej wykorzystają Scorecard do rozpoznawania potencjalnych zagrożeń bezpieczeństwa.

## Pomoc

Uruchom polecenie `x scorecard help`, aby otrzymać informacje o wszystkich dostępnych podpoleceniach i opcjach.

## Wyświetlanie wyniku bezpieczeństwa projektu (info/i)

Użyj podpolecenia `info` lub `i`, aby zobaczyć wynik OpenSSF Scorecard dla wskazanego projektu open source. Możesz podać adres projektu, na przykład adres repozytorium na GitHubie.

```bash
x scorecard info github.com/ossf/scorecard
```

To polecenie wyświetla wyniki punktacji projektu. Możesz też użyć parametrów `--json`, `--yaml`, `--csv`, aby określić format wyjścia:

```bash
x scorecard info --json github.com/ossf/scorecard  # Wyjście w formacie JSON
x scorecard info --yaml github.com/ossf/scorecard  # Wyjście w formacie YAML
x scorecard info --csv github.com/ossf/scorecard   # Wyjście w formacie CSV
```

## Wyszukiwanie obsługiwanych projektów (search/s)

Użyj podpolecenia `search` lub `s`, aby przeszukać projekty open source obsługiwane przez OpenSSF Scorecard. Możesz podać słowa kluczowe:

```bash
x scorecard search kubernetes
```

## Otwieranie raportu projektu (open)

Użyj podpolecenia `open`, aby otworzyć raport OpenSSF Scorecard dla wskazanego projektu:

```bash
x scorecard open github.com/ossf/scorecard
```

To otworzy stronę raportu Scorecard projektu (jeśli w systemie skonfigurowano domyślną przeglądarkę).

## Aktualizacja lokalnego indeksu (update)

Podpolecenie `update` służy do aktualizacji lokalnych danych indeksu Scorecard, dzięki czemu masz najnowsze informacje o projektach:

```bash
x scorecard update
```

## Przykłady

::::ul
:::li Wyświetlenie OpenSSF Scorecard projektu
`x scorecard info github.com/ossf/scorecard`
:::

:::li Wyszukanie projektów zawierających słowo kluczowe "kubernetes"
`x scorecard search kubernetes`
:::

:::li Otwarcie raportu OpenSSF Scorecard projektu
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard może pomóc ci ocenić bezpieczeństwo projektów open source
:::

## Więcej informacji

Odwiedź [https://x-cmd.com](https://x-cmd.com), aby dowiedzieć się więcej.
