---
url: /pl/mod/cd/cookbook-1.md
---

# x cd (1) - Katalog historii

## Interaktywne wyszukiwanie w katalogu historii

Uruchomienie polecenia `x cd` uruchamia w **x-cmd** interaktywną aplikację, w której użytkownicy mogą przeszukiwać katalogi historii i przechodzić do nich.

```sh
x cd
```

Ponadto `x cd` udostępnia polecenie `c` jako nazwę skróconą. Na przykład `c <dir>` jest równoważne `x cd <dir>`.

## Filtrowanie katalogów historii po słowie kluczowym

Uruchomienie polecenia `c ,[keyword]` sprawia, że interaktywna aplikacja wyświetla tylko katalogi historii powiązane ze słowem kluczowym.

Na przykład, aby interaktywna aplikacja wyświetlała tylko katalogi historii, których ścieżka zawiera ciąg „src":

```sh
c ,src           # Równoważne poleceniu `x cd ,src`
```

::: tip Szybki skok
Jeśli filtrowaniu po słowie kluczowym odpowiada tylko jeden katalog, aplikacja przejdzie do niego bezpośrednio, zamiast otwierać interaktywny interfejs.
:::

## Zachowanie oryginalnych przyzwyczajeń z poleceniem `cd`

Polecenie `c` zachowuje oryginalne przyzwyczajenia związane z poleceniem `cd`. Przejście z `cd` na `c` nie nakłada na użytkownika żadnego dodatkowego brzęchu.

::::ul
:::li `c ..` - Przejdź do katalogu nadrzędnego
:::li `c -` - Przejdź do poprzedniego katalogu
:::

:::
::::
