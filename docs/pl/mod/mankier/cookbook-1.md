---
url: /pl/mod/mankier/cookbook-1.md
---

# x mankier - narzędzie do wyszukiwania i przeglądania stron man w ManKier

`x mankier` to narzędzie wiersza poleceń do wyszukiwania i przeglądania stron man w ManKier. ManKier udostępnia dużą liczbę stron man poleceń uniksowych, a `x mankier` pozwala ci wygodnie się do tych informacji odwoływać.

## Wyjaśnianie poleceń

Użyj polecenia `explain` lub `e`, aby wyjaśnić polecenie shella:

```bash
x mankier explain ls -l
```

Zwróci to wyjaśnienie polecenia `ls -l`.

## Wyszukiwanie stron man

Użyj polecenia `query` lub `q`, aby przeszukać strony man:

```bash
x mankier query grep
```

To przeszuka wszystkie strony man zawierające "grep". Możesz użyć parametrów `-j`, `-c`, `-y`, aby wyprowadzać wyniki odpowiednio w formatach JSON, CSV i YAML. Parametr `--app` wyświetli wyniki w interfejsie interaktywnym.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Pobieranie szczegółów strony man

Użyj polecenia `page`, aby uzyskać szczegółowe informacje o konkretnej stronie man:

```bash
x mankier page grep.1
```

Zwróci to treść strony man polecenia `grep`. Podobnie parametry `-j` i `-y` sterują formatem wyjścia.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Pobieranie treści sekcji strony man

Użyj polecenia `section`, aby pobrać treść z konkretnej sekcji strony man:

```bash
x mankier section grep.1 NAME
```

Zwróci to treść sekcji "NAME" na stronie man polecenia `grep`. Parametry `--json` i `--txt` sterują formatem wyjścia.

## Pobieranie informacji referencyjnych strony man

Użyj polecenia `ref`, aby pobrać wszystkie odnośniki prowadzące do wskazanej strony man i z niej wychodzące:

```bash
x mankier ref grep.1
```

Zwróci to wszystkie informacje o odnośnikach związanych ze stroną man `grep.1`. Parametr `-j` steruje formatem wyjścia.

## Wyszukiwanie za pomocą DuckDuckGo

Użyj polecenia `ddgo` lub `:` w połączeniu z DuckDuckGo, aby szukać informacji na stronie ManKier:

```bash
x mankier : awk
```

To wykorzysta DuckDuckGo do wyszukania informacji związanych z "awk" na stronie ManKier.

::: tip
ManKier udostępnia bogate strony man poleceń uniksowych i jest doskonałym zasobem do nauki poleceń Linux/Unix
:::

## Więcej informacji

Odwiedź [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier), aby dowiedzieć się więcej.
