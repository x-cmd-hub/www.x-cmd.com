---
url: /pl/mod/kev/cookbook-1.md
---

# x kev - Narzędzie do odpytywania Known Exploited Vulnerabilities (KEV)

## Wprowadzenie

Moduł `x kev` to narzędzie wiersza poleceń do odpytywania katalogu Known Exploited Vulnerabilities (KEV). Narzędzie daje dwie główne funkcje: wypisanie wszystkich podatności KEV oraz wypisanie N najważniejszych podatności KEV.

## Użycie

Moduł `x kev` obsługuje następujące podpolecenia:

### Polecenie `ls`

Wypisuje wszystkie podatności z katalogu KEV.

```bash
x kev ls
```

To polecenie wypisze wszystkie informacje o podatnościach z katalogu KEV.

### Polecenie `top`

Wypisuje N najważniejszych podatności z katalogu KEV.

```bash
x kev top <number>
```

Gdzie `<number>` to liczba podatności do wypisania. Na przykład, aby wypisać 100 najważniejszych podatności, użyj:

```bash
x kev top 100
```

To polecenie wypisze informacje o N najważniejszych podatnościach z katalogu KEV.

## Przykłady użycia

Oto kilka przykładów użycia modułu `x kev`:

::::ul
:::li Wypisz wszystkie podatności KEV
```bash
x kev ls
```
To polecenie wypisuje wszystkie podatności z katalogu KEV.
:::

:::li Wypisz 100 najważniejszych podatności KEV
```bash
x kev top 100
```
To polecenie wypisuje 100 najbardziej wpływowych podatności z katalogu KEV.
:::
::::

::: tip
Katalog KEV pochodzi z CISA (Cybersecurity and Infrastructure Security Agency) i zawiera informacje o podatnościach, których wykorzystanie w praktyce zostało potwierdzone.
:::

## Więcej informacji

Zapraszamy na naszą stronę główną [https://x-cmd.com](https://x-cmd.com), aby dowiedzieć się więcej.
