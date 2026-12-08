---
url: /pl/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Klasyfikuje treść do predefiniowanych kategorii za pomocą LLM (--category definiuje kandydatów, argument pozycyjny `-` czyta stdin)


::: info classify używa LLM do automatycznej klasyfikacji treści do predefiniowanych kategorii.
Zdefiniuj kategorie kandydujące za pomocą --category &lt;name&gt; &lt;description&gt; (wielokrotnego użytku).

Treść do klasyfikacji przekazywana jest jako argumenty; wiodący `-` (lub `--pipe`, przed argumentami treści) czyta ze stdin/potoku,

a jeśli podano też argumenty, stdin jest dołączany jako blok &lt;STDIN&gt;.

Bez treści (i bez `-`) kończy się błędem.

Wynik ma dwie części: nazwa kategorii w pierwszej linii, po niej wieloliniowy powód w markdownie.

Jeśli nic nie pasuje, kategorią jest UNKNOWN, a powód wypisuje kandydatów w kolejności prawdopodobieństwa.
:::


## Przykłady

Przykład: sklasyfikuj opinie użytkowników

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Przykład: użyj `-`, aby sklasyfikować treść z potoku

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Użycie

```sh
x agent classify [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-`, `--pipe` | Odczytuje zawartość ze stdin/potoku i dołącza ją jako blok &lt;STDIN&gt; po zawartości argumentów (musi poprzedzać argumenty treści) |
| `--category` | Definiuje kategorię kandydującą: --category &lt;name&gt; &lt;description&gt; (wielokrotnego użytku) |
