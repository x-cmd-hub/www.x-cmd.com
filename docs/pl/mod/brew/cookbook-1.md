---
url: /pl/mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - Interaktywny interfejs i zarządzanie mirrorami

## Interaktywne wyszukiwanie oprogramowania

Uruchomienie polecenia `x brew` uruchamia w **x-cmd** interaktywną aplikację `fzf`, w której możesz szukać różnych narzędzi i informacji o ich instalacji.

```sh
x brew
```

![x brew](/pl/image/mod/brew.1_1.webp)

W interaktywnej aplikacji lewa kolumna pokazuje nazwy pakietów, a panel po prawej wyświetla informacje o instalacji, takie jak wersja i zależności.

## Zmiana źródła mirrorów Homebrew

`x brew` konfiguruje źródła pobierania `Homebrew` za pomocą pliku `$HOMEBREW_PREFIX/etc/homebrew/brew.env`.

Użyj poniższego polecenia, aby ustawić `Homebrew` na pobieranie z mirrora Uniwersytetu Tsinghua:

```sh
x brew mirror set tuna
```

Ponadto `x brew` obsługuje ustawianie mirrorów z Alibaba Cloud, USTC i innych. Możesz je wyświetlić poleceniem `x brew mirror ls`.

## Typowe polecenia

::::ul
:::li Instalacja pakietu
```sh
x brew install node
```
:::

:::li Wyszukiwanie pakietu
```sh
x brew search python
```
:::

:::li Wypisywanie zainstalowanych
```sh
x brew list
```
:::

:::li Aktualizacja wszystkich
```sh
x brew upgrade all
```
:::
::::

::: tip
Wolne pobieranie w Homebrew na macOS? Spróbuj `x brew mirror set tuna`, aby przejść na mirror Tsinghua!
:::

---
[Więcej] Aby dowiedzieć się więcej o module brew, odwiedź oficjalną stronę x-cmd — x-cmd.com/mod/brew
