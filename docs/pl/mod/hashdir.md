---
url: /pl/mod/hashdir.md
---
# x hashdir

Oblicza kryptograficzny skrót zawartości katalogu, rekurencyjnie

przechodząc przez wszystkie pliki i podkatalogi. Wynik zawiera wartość

skrótu i ścieżkę względną każdego pliku, co pozwala zweryfikować

integralność katalogu lub wykryć zmiany w czasie.



Domyślnym algorytmem jest MD5, jeśli nie podano innego.


::: tip Format wyjścia: "&lt;skrót&gt; &lt;ścieżka_względna&gt;"
Katalogi są wymieniane bez skrótu (tylko ścieżka)

Pliki są sortowane alfabetycznie dla spójnych wyników
:::


## Przykłady

Przykład: Oblicz skrót MD5 zawartości katalogu (domyślny algorytm)

```sh
x hashdir /path/to/dir
```

Przykład: Oblicz skrót MD5 katalogu

```sh
x hashdir --md5 /path/to/dir
```

Przykład: Oblicz skrót SHA1 katalogu

```sh
x hashdir --sha1 /path/to/dir
```

Przykład: Oblicz skrót SHA256 katalogu

```sh
x hashdir --sha256 /path/to/dir
```

Przykład: Oblicz skrót SHA384 katalogu

```sh
x hashdir --sha384 /path/to/dir
```

Przykład: Oblicz skrót SHA512 katalogu

```sh
x hashdir --sha512 /path/to/dir
```

Przykład: Zapisz skrót katalogu do pliku do późniejszego porównania

```sh
x hashdir --sha1 ./project > project.sha1
```

Przykład: Porównaj bieżący skrót katalogu z oczekiwanymi wartościami

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Przykład: Utwórz hash bazowy dla kontroli wersji

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

Przykład: Oblicz skrót SHA512 katalogu web

```sh
x hashdir --sha512 /var/www
```

Przykład: Oblicz skrót katalogu konfiguracyjnego

```sh
x hashdir --sha256 /etc/nginx
```

Przykład: Wypisz skróty bieżącego katalogu posortowane według nazwy pliku

```sh
x hashdir --md5 . | sort
```

Przykład: Oblicz i zapisz skrót katalogu kopii zapasowej

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

Przykład: Porównaj katalog źródeł z katalogiem dystrybucji

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

Przykład: Śledź zmiany katalogu w git

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Użycie

```sh
x hashdir [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--md5` |  | Oblicz skrót katalogu algorytmem MD5 (domyślny) |
| `--sha1` |  | Oblicz skrót katalogu algorytmem SHA1 |
| `--sha256` |  | Oblicz skrót katalogu algorytmem SHA256 |
| `--sha384` |  | Oblicz skrót katalogu algorytmem SHA384 |
| `--sha512` |  | Oblicz skrót katalogu algorytmem SHA512 |
