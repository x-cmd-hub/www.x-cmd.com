---
url: /pl/mod/column.md
---
# x column

Implementacja GNU `column` w awk, w 100% zgodna — wyrównuje tekst rozdzielany do tabeli lub układa wiersze obok siebie; na terminalu wiersz tytułowy jest automatycznie odwracany; tryb tabeli obsługuje osobny kolor dla każdej kolumny i podkreślenie co N wierszy


::: tip
Używaj bezpośrednio jak `column`: `x column -t -s : file` to to samo co GNU `column -t -s : file`, opcje na początku
:::

::: tip
`--tsv` to skrót dla `-t -s $'\t'`; `--csv` najpierw przepuszcza wejście przez `x tsv fromcsv`, a następnie układa je w tabelę TSV, poprawnie obsługując pola w cudzysłowie
:::

::: tip
Domyślnym separatorem jest spacja, a ciągi spacji są scalane (tak jak w GNU column); dodaj -n, aby zachować puste komórki
:::

::: tip
Bez -t działa tryb wypełniania: każdy wiersz to jeden wpis, układany obok siebie w obrębie `-c <width>` (domyślnie szerokość terminala, w razie czego 80); idealne dla `ls | x column`
:::

::: tip
Kolorowanie uwzględnia tty: wiersz tytułowy (wiersz 1) jest wyświetlany w negatywie (`\033[7m...\033[0m`), gdy stdout jest terminalem, a przy przekierowaniu lecą surowe bajty — dzięki temu `... | grep` pozostaje czyste
:::

::: tip
NO_COLOR=1 wyłącza kolor, --color wymusza włączenie, --no-color wymusza wyłączenie
:::

::: tip
W środku czysty shell + awk: parsowanie odbywa się w lib/main, wyrównywanie i kolor w lib/awk/table.awk i lib/awk/fill.awk
:::

::: tip
Gotowy zamiennik w środowiskach bez `column` (kontenery busybox, obrazy Alpine, minimalny rootfs): działa, gdy dostępne są dash + awk, bez dodatkowych zależności
:::


## Przykłady

Przykład: Zrób tabelę z wyjścia TSV pliku /etc/passwd

```sh
x passwd --tsv | x column --tsv
```

Przykład: Zrób tabelę z wyjścia epoch river (automatycznie TSV przy potoku)

```sh
x epoch river | x column --tsv
```

Przykład: Zrób tabelę z wyjścia CSV (--csv obsługuje pola w cudzysłowie)

```sh
x csv file.csv | x column --csv
```

Przykład: Zrób tabelę z wyjścia `ps` (domyślnie spacje, ciągi spacji są scalane)

```sh
ps -eo pid,user,comm | x column -t
```

Scenariusz: bez -t: ułóż wyjście `ls` w kolumny obok siebie (dopasowane do szerokości terminala)

```sh
ls | x column
```

Scenariusz: wymuś wyjście bez koloru (przestrzega konwencji NO_COLOR)

```sh
NO_COLOR=1 x column -t -s : file
```

Scenariusz: wymuś kolory i przekaż do `less -R` do przewijania stron

```sh
x column -t -s : --color file | less -R
```

## Użycie

```sh
x column
```