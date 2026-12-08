---
url: /pl/mod/hash/cookbook-1.md
---

# x hash - Obliczanie sum kontrolnych plików

Polecenie `x hash` służy do obliczania sum kontrolnych MD5, SHA1, SHA256, SHA384 i SHA512 dla plików. Obsługuje wiele podpoleceń i parametrów, dzięki czemu użytkownicy mogą elastycznie obliczać sumy kontrolne zgodnie ze swoimi potrzebami.

## Szybki start

Najprostsze użycie to bezpośrednie podanie ścieżki pliku:

```bash
x hash <file_path>
```

To oblicza i wypisuje sumę kontrolną SHA1 pliku. Jeśli system obsługuje `shasum`, używa `shasum`; w przeciwnym razie używa `sha1sum`.

Aby obliczyć inne rodzaje sum kontrolnych, możesz użyć następujących podpoleceń:

::::ul
:::li `md5`
Oblicza sumę kontrolną MD5
:::

:::li `sha1`
Oblicza sumę kontrolną SHA1
:::

:::li `sha256`
Oblicza sumę kontrolną SHA256
:::

:::li `sha384`
Oblicza sumę kontrolną SHA384
:::

:::li `sha512`
Oblicza sumę kontrolną SHA512
:::
::::

Na przykład, aby obliczyć sumę kontrolną MD5 pliku:

```bash
x hash md5 <file_path>
```

## Przetwarzanie wielu plików

Polecenie `x hash` może przetwarzać wiele plików jednocześnie. Wystarczy podać ścieżki plików jako kolejne parametry:

```bash
x hash <file1> <file2> <file3>
```

Wynik pokaże sumy kontrolne SHA1 każdego pliku w podanej kolejności.

## Odczytywanie danych ze standardowego wejścia

Jeśli nie musisz wskazywać pliku, możesz obliczyć sumę kontrolną danych wprost ze standardowego wejścia:

```bash
echo "Hello, world!" | x hash
```

To oblicza sumę kontrolną SHA1 ciągu „Hello, world!”. Analogicznie możesz łączyć potoki z innymi podpoleceniami, aby przetwarzać standardowe wejście.

## Weryfikowanie sum kontrolnych

`x hash` udostępnia podpolecenia `verify` i `assert` do weryfikowania sum kontrolnych:

### Polecenie `verify`

Polecenie `verify` porównuje sumę kontrolną pliku ze znaną wartością. Algorytm wywnioskuje automatycznie na podstawie długości sumy kontrolnej.

```bash
x hash verify <file_path> <checksum>
```

Na przykład:

```bash
x hash verify myfile.txt a1b2c3d4e5f678901234567890abcdef
```

To polecenie wypisuje wynik weryfikacji do logu.

### Polecenie `assert`

Polecenie `assert` jest podobne do `verify`, ale zwraca kod wyjścia:

- 0: suma kontrolna się zgadza
- 1: suma kontrolna się nie zgadza
- 2: nie udało się ustalić algorytmu

::: tip
Polecenie `assert` można wygodnie używać w skryptach do weryfikacji sum kontrolnych.
:::

```bash
x hash assert <file_path> <checksum>
```

## Wyjście informacyjne (`info`)

Podpolecenie `info` wypisuje sumy kontrolne MD5, SHA1, SHA256, SHA384 i SHA512 pliku.

```bash
x hash info <file_path>
```

## Podsumowanie

Polecenie `x hash` to potężne narzędzie do wygodnego obliczania i weryfikowania sum kontrolnych plików, przydatne w rozmaitych scenariuszach, takich jak kontrola integralności pakietów oprogramowania czy weryfikacja spójności danych. Jego zwięzły interfejs wiersza poleceń i elastyczne opcje sprawiają, że łatwo nim używać i integrować go z innymi skryptami.
