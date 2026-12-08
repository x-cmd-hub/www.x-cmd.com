---
url: /pl/start/developer.md
---

# Wprowadzenie dla deweloperów

Z perspektywy pasjonata skryptów cel x-cmd można ująć w jednym zdaniu:

> Jak sprawić, by pisane przez nas skrypty szybko wdrażały się i działały w różnych środowiskach.

## Problemy do rozwiązania

::::ol
:::li Pobranie skryptu
:::

:::li Instalacja zależności uruchomieniowych
Pobranie środowiska języka skryptowego na żądanie, wywołanie instalacji bibliotek zależności, wywołanie wykonania
:::
::::

Gdybyśmy poszli w TypeScript/Node.js albo Golang, byłoby to dość łatwe. Pierwsza wersja była w istocie napisana w TypeScript i realizowała funkcjonalność podobną do npx. Później, z powodu problemów z wydajnością uruchamiania, została przepisana w Go. Dopiero trzy lata temu zaczęliśmy szukać rozwiązań w bashu i posix-shellu. Po trzech latach poszukiwań x-cmd ostatecznie ukształtował się.

## Dzisiejszy x-cmd potrafi zasadniczo to, co asdf

::::ul
:::li Pokrycie funkcji
funkcjonalność asdf (asdf = nvm + pyenv + sdkman + różne menedżery środowisk językowych)
:::

:::li Różnice techniczne
asdf jest napisany w bashu, x-cmd używa bardziej kompatybilnego posix-shella i awka. Jako późniejszy gracz x-cmd ma znacznie mniejszy narzut ładowania i uruchamiania
:::

:::li Liczba pakietów
Narzędzi instalowanych przez asdf (800+) jest relatywnie więcej niż w x-cmd (500+). Aby zapewnić stabilność i bezpieczeństwo źródeł pobierania, x-cmd bezpośrednio przepakowuje i wydaje większość narzędzi, co jest ogromną pracą
:::

:::li Komplementarność ekosystemów
x-cmd udostępnia moduł asdf; użytkownicy asdf mogą użyć modułu asdf, by bezpośrednio korzystać z rozległego ekosystemu asdf. asdf zależy od gita; x-cmd może automatycznie pobrać i zainstalować gita w lokalnym środowisku użytkownika, gdy globalna instalacja gita nie jest wygodna, zgodnie z zasadą minimalnej inwazyjności
:::
::::

## Rozbudowa Gita

::::ul
:::li Moduł git
Dostarcza rozbudowę typowych poleceń z obszaru Gita — na przykład trwałego usuwania pliku z repozytorium
:::

:::li Moduł gitconfig
Dostarcza deklaratywną konfigurację projektów
:::

:::li githook
Dostarcza funkcjonalność podobną do husky
:::

:::li Narzędzia CLI
Lekkie, ale wysoce interaktywne [gh](/pl/mod/gh.md), [gt](/pl/mod/gt.md) i inne popularne CLI usług gitowych zaimplementowane w sh/awk
:::
::::

## AI/LLM

(Do uzupełnienia)

## Rozbudowa dla różnych systemów środowisk deweloperskich

(Do uzupełnienia)

## Szybki dostęp do narzędzi CLI usług chmurowych

(Do uzupełnienia)
