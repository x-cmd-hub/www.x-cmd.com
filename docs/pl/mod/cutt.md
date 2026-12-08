---
url: /pl/mod/cutt.md
---
# x cutt

wyświetlanie w formie tabelarycznej przy użyciu danych macierzowych

## Przykłady

Wybierz wiersze 1-3 i kolumnę 2 z danych oddzielonych spacjami

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

Polecenie `x ascii` wyprowadza tabelę TSV do potoku. `x cutt --tab` wybiera wiersze od 100 do N oraz kolumny 1, 3 i od 6 do końca.

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

Określ dwukropek jako separator za pomocą -d i wybierz drugą kolumnę wszystkich wierszy

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

Wyświetl danie drugiej kolumny wierszy od 1 do 3 w danych macierzowych

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

Wyświetl danie drugiej kolumny wierszy 1 i 3 w danych macierzowych

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

Użyj --tab, aby wymusić wyjście rozdzielone tabulatorami dla danych TSV

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

Użyj --normal, aby zignorować wykrywanie tabulatora i wymusić dzielenie po białych znakach z wyjściem rozdzielonym spacjami

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

Użyj -d, aby określić własny separator dwukropka

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Użycie

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Zakres wierszy [początek:koniec]. Początek i koniec to indeksy liczone od 1. Dla jednego wiersza użyj pojedynczej liczby. Liczba ujemna oznacza przesunięcie od końca pliku (np. -1 to ostatni wiersz, -2 przedostatni). Zakresy są włączne. |
| `#2` | Zakres kolumn [początek:koniec]. Początek i koniec to indeksy liczone od 1. Dla jednej kolumny użyj pojedynczej liczby. Liczba ujemna oznacza przesunięcie od końca wiersza (np. -1 to ostatnia kolumna, -2 przedostatnia). Zakresy są włączne. |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-d` |  | Określ znak lub ciąg znaków używany do oddzielania kolumn w danych wejściowych. Jeśli pominięto, polecenie spróbuje automatycznie wykryć separator. |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--auto` | Tryb domyślny. Odczytuje pierwszy wiersz wejścia; jeśli zawiera znak tabulacji (\t), separatory pól wejścia i wyjścia zostają ustawione na tabulator. W przeciwnym razie stosowane jest domyślne dzielenie AWK według białych znaków. |
| `--tab`, `--tsv` | Wymuś użycie tabulatora jako separatora pól dla wejścia i wyjścia. |
| `--normal` | Użyj domyślnego separatora pól AWK. Pola są dzielone białymi znakami (spacje, tabulatory itd.), a pola wyjściowe są łączone pojedynczą spacją. Nie wykonuje się automatycznego wykrywania. |
