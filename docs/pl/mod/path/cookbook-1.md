---
url: /pl/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - zarządzanie zmienną PATH

## Interaktywny podgląd katalogów w PATH

Po wykonaniu polecenia `x path` **x-cmd** udostępni interaktywną aplikację, w której użytkownicy mogą zobaczyć katalogi dodane przez PATH oraz bardziej szczegółowe informacje.

```sh
x path
```

![x path](/pl/image/mod/path.1_1.webp)

W aplikacji interaktywnej lewa kolumna pokazuje katalogi dodane przez PATH, a prawa — pliki wykonywalne znajdujące się w tych katalogach. Aplikacja umożliwia także dalsze przeglądanie informacji o plikach wykonywalnych.

::: tip
Po wybraniu pozycji i naciśnięciu Enter x-cmd udostępni menu operacji kolejnego kroku, na przykład przejście do wybranego katalogu, usunięcie wybranego katalogu z PATH i tym podobne.
:::

## Użyj podpolecenia rm, aby usunąć katalogi z PATH

`x path` wpływa wyłącznie na zmienną PATH w bieżącym środowisku sesji; nie wpłynie na zmienną PATH w środowisku globalnym.

Na przykład, aby usunąć katalog `/opt/homebrew/bin` dodany przez zmienną PATH w bieżącym środowisku sesji:

```sh
x path rm /opt/homebrew/bin
```

## Użyj podpolecenia uniq, aby usunąć zduplikowane katalogi z PATH

Gdy w PATH istnieje kilka identycznych katalogów, użycie polecenia `x path rm <dir>` usunie wszystkie wystąpienia tego katalogu z PATH.

Jeśli chcesz usunąć zduplikowane katalogi, wykonanie polecenia `x path uniq` szybko je usunie.

```sh
x path uniq
```

::: info
x path uniq może szybko usunąć zduplikowane katalogi z PATH, dzięki czemu PATH pozostaje czysty
:::
