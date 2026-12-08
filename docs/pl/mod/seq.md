---
url: /pl/mod/seq.md
---
# x seq

Generuje ciągi liczb z taką samą funkcjonalnością jak GNU seq, ale z zwartą składnią zakresu oddzieloną dwukropkiem (`start:step:end`) oraz możliwością wywoływania poleceń powłoki lub wstrzykiwania funkcji dla każdego elementu.



Różnice w porównaniu z GNU seq:
- Używa `:` jako separatora zakresu — `x seq 1:10` zamiast `seq 1 10`
- Obsługuje wywołania powłoki — przekaż wyrażenie powłoki, polecenie `eval` lub nazwę funkcji, aby przetworzyć każdą liczbę
- Obsługuje wbudowany kod awk — napisz `{ ... }`, aby użyć awk do iteracji i przetwarzania
- Domyślnie czysta pętla powłoki — bez narzutu zewnętrznych procesów, idealna dla małych zakresów


::: tip
W trybie awk zmienną pętli jest `e`. Napisz `{ print e ** 2; }`, aby wypisać kwadraty.
:::

::: tip
Użyj przedrostka `awk`, aby przekazać pełny program awk z blokami BEGIN/END: `x seq awk 1:10 '...'`.
:::

::: tip
Składnia zakresu: `end` → od 1 do end; `start:end` → od start do end (krok automatyczny); `start:step:end` → pełna kontrola.
:::

::: tip
Ciągi malejące są wykrywane automatycznie: `x seq 10:1` generuje 10, 9, …, 1 (krok staje się -1).
:::

::: tip
Domyślnie używa czystej pętli powłoki (bez zewnętrznego polecenia) — przy małych zakresach unika kosztu uruchamiania procesów. Dla dużych zbiorów danych lub złożonego przetwarzania użyj trybu awk `{ ... }`.
:::

::: tip
Ciąg malejący jest wykrywany automatycznie (np. `x seq 10:1` generuje od 10 do 1). GNU seq wymaga jawnego ujemnego kroku (`seq 10 -1 1`) — `seq 10 1` nic nie wypisuje. BSD seq wyznacza kierunek tak jak `x seq`.
:::


## Przykłady

Wypisuje liczby od 1 do 10 (tak samo jak `seq 1 10`).

```sh
x seq 10
```

Wypisuje liczby od 5 do 10.

```sh
x seq 5:10
```

Wypisuje liczby od 10 do 1 w porządku malejącym (krok automatycznie -1).

```sh
x seq 10:1
```

Wypisuje liczby 0, 5, 10, …, 50 z krokiem 5.

```sh
x seq 0:5:50
```

Wypisuje kwadraty liczb od 1 do 10 za pomocą wbudowanego kodu awk.

```sh
x seq 1:10 '{ print e ** 2; }'
```

Wypisuje kwadraty używając wyrażenia arytmetycznego powłoki.

```sh
x seq 1:10 '"$((e**2))"'
```

Wypisuje liczby od 001 do 010 z wypełnieniem zerami.

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

Używa funkcji powłoki do przetwarzania każdej liczby.

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

Pełny tryb awk z blokiem BEGIN — kumuluje A podczas iteracji.

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x seq awk](/pl/mod/seq/awk.md) | Użyj `x seq awk <range> '<awk-body>'`, aby uruchomić pełny program awk. Iteracją steruje wewnętrznie awk. Treść awk powinna definiować treść funkcji `iter(e)` (domyślnie: `{ print e; }`). Możesz też dołączyć bloki BEGIN/END dla inicjalizacji i zakończenia. |
