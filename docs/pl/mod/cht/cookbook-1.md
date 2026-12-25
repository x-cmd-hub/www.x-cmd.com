---
url: /pl/mod/cht/cookbook-1.md
---

# x cht - Ściągawka z poleceń w terminalu dla deweloperów

## Wprowadzenie

Moduł `x cht` to potężne narzędzie wiersza poleceń, które pomaga deweloperom szybko znajdować ściągawki dla różnych poleceń i języków programowania. Źródłem danych modułu jest [cheat.sh](https://cht.sh/), społecznościowa baza wiedzy zawierająca liczne języki programowania, systemy baz danych oraz polecenia Unixa/Linuksa. `x cht` podaje zwięzłe i jasne przykłady do szybkiego odwołania i wyszukiwania konkretnych funkcji — jak „ściągawka”, którą zawsze masz przy sobie.

::: tip
W porównaniu z obszerną dokumentacją pomocy `x cht` podaje bardziej zwięzłe i łatwiejsze do zrozumienia przykłady użycia, pomagając Ci szybko opanować polecenia. Uzupełnia `x tldr` oraz tradycyjną dokumentację pomocy:
- `x tldr`: podaje najczęściej używane krótkie przykłady
- Dokumentacja pomocy: podaje szczegółowe wyjaśnienia
- `x cht`: obejmuje różne funkcje i sposoby użycia poleceń
:::


## Główne funkcje

`x cht` oferuje następujące główne funkcje:

:::: ul

::: li **Bezpośrednie wyszukiwanie**
Uruchom `x cht <command|language>`, aby otrzymać ściągawkę dla polecenia lub języka — na przykład `x cht ls`, `x cht python`.
:::

::: li **Wyszukiwanie po słowach kluczowych**
`x cht -s <keyword>` przeszukuje ściągawki z opcjami ignorowania wielkości liter, rekurencyjności i granic słów — na przykład `x cht -s python`, `x cht -s -r regex`.
:::

::: li **Specjalne rodzaje ściągawek**
Dostępne są również:

- `x cht :learn <language>` — wprowadzenia w stylu `learn-x-in-minutes`
- `x cht :1line <language>` — zestawienia jednolinijkowców
- `x cht :weirdness <language>` — dziwne lub zabawne fragmenty

:::

::::

## Przykłady użycia

Oto kilka przykładów użycia `x cht`:

::::ul

::: li Pobierz ściągawkę polecenia `ls`:

```bash
x cht ls
```
:::

::: li Pobierz ściągawkę języka Python:

```bash
x cht python
```
:::

::: li Wyszukaj ściągawki zawierające słowo kluczowe „regex” (ignorowanie wielkości liter, wyszukiwanie rekurencyjne):

```bash
x cht -s -i -r regex
```
:::

::: li Pobierz ściągawkę Pythona przyjazną początkującym:

```bash
x cht :learn python
```
:::

::: li Pobierz zestawienie jednolinijkowców dla Pythona:

```bash
x cht :1line python
```
:::

::: li Wypisz wszystkie dostępne ściągawki:

```bash
x cht -l
```
:::

::: li Zobacz informacje pomocy `x cht`:

```bash
x cht -h  # lub x cht --help albo x cht :h
```
:::

::::


## Podsumowanie

`x cht` to wydajne i wygodne narzędzie wiersza poleceń, które pomaga deweloperom szybko znajdować ściągawki dla różnych poleceń i języków programowania, znacząco podnosząc wydajność pracy. Dzięki zwięzłym poleceniom i potężnym możliwościom wyszukiwania `x cht` staje się sprawnym asystentem w Twoim procesie rozwoju. Zalecamy używanie go razem z `x tldr` i dokumentacją pomocy, aby mieć pełniejszy obraz.
