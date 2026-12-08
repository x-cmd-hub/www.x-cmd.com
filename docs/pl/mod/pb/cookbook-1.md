---
url: /pl/mod/pb/cookbook-1.md
---

# x pb - narzędzie do kopiowania i wklejania w wierszu poleceń

`x pb` to potężne narzędzie wiersza poleceń, które pozwala wygodnie wykonywać operacje kopiowania i wklejania w środowiskach wiersza poleceń. Potrafi skopiować wyjście polecenia lub zawartość tekstową do schowka oraz wkleić zawartość ze schowka do wiersza poleceń.

## Szybki start

`x pb` udostępnia proste i wygodne polecenia:

::::ul
:::li Kopiowanie
`x pb c <content>` kopiuje `<content>` do schowka. `<content>` może być ciągiem tekstowym albo danymi odczytanymi z potoku
:::

:::li Wklejanie
`x pb p` wkleja zawartość ze schowka do wiersza poleceń
:::
::::

## Przykłady użycia

### Kopiowanie tekstu

Skopiuj tekst "Hello, world!" do schowka:

```bash
x pb c "Hello, world!"
```

### Kopiowanie danych z potoku

Skopiuj wyjście polecenia `ls -l` do schowka:

```bash
ls -l | x pb c
```

Jest to równoznaczne z:

```bash
x pb c < <(ls -l)
```

### Kopiowanie zawartości pliku

Skopiuj zawartość pliku `data.csv` do schowka:

```bash
x pb c < data.csv
```

Albo bardziej zwięźle:

```bash
x pb < data.csv
```

### Wklejanie zawartości schowka

Wklej zawartość ze schowka do wiersza poleceń:

```bash
x pb p
```

## Bardziej zaawansowane użycie

`x pb` obsługuje skrócone polecenia:

::::ul
:::li `x pb c`
Równoważne `x pb --copy` lub `x pb -c`
:::

:::li `x pb p`
Równoważne `x pb --paste` lub `x pb -p`
:::

:::li `x pb cp`
Równoważne `x pb --copy` lub `x pb -c`
:::
::::

## Podsumowanie

`x pb` to sprawny i wygodny sposób obsługi operacji kopiowania i wklejania w wierszu poleceń, szczególnie przydatny przy pracy z wyjściem poleceń lub przekazywaniu danych innym programom. Zwięzłe polecenia i elastyczne użycie sprawiają, że jest to niezbędne narzędzie do obsługi danych tekstowych w wierszu poleceń.
