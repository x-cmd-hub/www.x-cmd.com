---
url: /pl/mod/pkg/cookbook-1.md
---

# x pkg - pobieranie i zarządzanie narzędziami wiersza poleceń

Martwisz się o instalowanie narzędzi wiersza poleceń? Nie chcesz korzystać ze skomplikowanych menedżerów pakietów? `x pkg` jest stworzone właśnie dla ciebie! Ponad 500 wyselekcjonowanych narzędzi, bez potrzeby uprawnień root, instalacja jednym kliknięciem i gotowe do użycia.

## Szybki start

Zainstaluj narzędzia jedną linią:

```sh
x pkg install jq       # Zainstaluj jq
x pkg install fzf     # Zainstaluj fzf
x pkg install bat     # Zainstaluj bat
```

## Trzy tryby użycia

`x pkg` oferuje elastyczne możliwości użycia:

::::ul
:::li Uruchamianie bezpośrednie
Bez instalacji, bezpośrednie wywołanie, bez zaśmiecania środowiska
```sh
x jq '.foo' data.json
```
:::

:::li Użycie w sesji
Dostępne w bieżącej sesji shella
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li Instalacja globalna
Na stałe dodane do PATH, dostępne we wszystkich shellach
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## Wyszukiwanie narzędzi

Nie wiesz, czy potrzebne narzędzie jest dostępne? Zacznij od wyszukania:

```sh
x pkg search json      # Szukaj narzędzi związanych z JSON
x pkg search git       # Szukaj narzędzi związanych z Git
x pkg ls               # Wypisz wszystkie dostępne narzędzia
```

## Zarządzanie narzędziami

Zarządzanie zainstalowanymi narzędziami jest równie proste:

```sh
x pkg ls installed     # Zobacz zainstalowane narzędzia
x pkg rm <tool>        # Odinstaluj narzędzie
x pkg upgrade          # Zaktualizuj narzędzia
```

## Kategorie narzędzi

`x pkg` zbiera różne powszechnie używane narzędzia:

*   **Narzędzia deweloperskie**: git, docker, kubectl
*   **Przetwarzanie tekstu**: jq, yq, fzf, bat
*   **Narzędzia systemowe**: htop, btop, curl, wget
*   **Narzędzia sieciowe**: httpie, curlie

::: tip
Wszystkie narzędzia są testowane i optymalizowane, aby zapewnić stabilną pracę na różnych platformach. Nie musisz się martwić o problemy z zależnościami!
:::
