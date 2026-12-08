---
url: /pl/mod/hash.md
---
# x hash

Oblicza kryptograficzne sumy kontrolne dla plików lub danych ze standardowego wejścia.

Obsługuje algorytmy MD5, SHA1, SHA256, SHA384 i SHA512.

Automatycznie wykrywa dostępne narzędzia systemowe (md5sum, sha1sum, shasum itd.)

i w razie potrzeby korzysta z narzędzi cosmo.



Integralność pliku można zweryfikować za pomocą assert (z wyjściem) lub match (po cichu, dla skryptów).


::: tip Obsługiwane algorytmy:
- md5: 32 znaki szesnastkowe (128 bitów)
- sha1: 40 znaków szesnastkowych (160 bitów)
- sha256: 64 znaki szesnastkowe (256 bitów)
- sha384: 96 znaków szesnastkowych (384 bitów)
- sha512: 128 znaków szesnastkowych (512 bitów)



Użyj "assert", aby uzyskać czytelny wynik weryfikacji.

Użyj "match" w skryptach (zwraca 0/1/2, bez wyjścia).

"verify" jest aliasem dla "assert".
:::


## Przykłady

Przykład: oblicz sumę SHA1 dla file.txt

```sh
x hash file.txt
```

Przykład: oblicz sumę MD5 dla pliku

```sh
x hash md5 file.txt
```

Przykład: oblicz sumę SHA1 dla pliku

```sh
x hash sha1 file.txt
```

Przykład: oblicz sumę SHA256 dla pliku

```sh
x hash sha256 file.txt
```

Przykład: oblicz sumę SHA384 dla pliku

```sh
x hash sha384 file.txt
```

Przykład: oblicz sumę SHA512 dla pliku

```sh
x hash sha512 file.txt
```

Przykład: wypisz wszystkie typy sum dla pliku (MD5/SHA1/SHA256/SHA384/SHA512)

```sh
x hash info file.txt
```

Przykład: oblicz sumę dla tekstu z potoku

```sh
echo "hello" | x hash
```

Przykład: oblicz SHA256 ciągu bez znaku nowej linii

```sh
echo -n "password" | x hash sha256
```

Przykład: oblicz MD5 dla wielu plików .txt

```sh
x hash md5 *.txt
```

Przykład: oblicz SHA256 dla wielu typów plików

```sh
x hash sha256 *.py *.sh
```

Przykład: sprawdź sumę MD5 pliku (pokazuje komunikat zgodności lub niezgodności)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

Przykład: zweryfikuj sumę pliku (alias dla assert)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

Przykład: po cichu porównaj sumę pliku (zwraca 0 przy zgodności, 1 przy niezgodności, dla skryptów)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

Przykład: sprawdź, czy suma pliku zmieniła się względem oczekiwanej

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

Przykład: zweryfikuj integralność pobranego pliku ISO

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

Przykład: zainstaluj narzędzia haszujące cosmo dla większej wydajności

```sh
x hash speedup
```

Przykład: oblicz sumę pliku systemowego do audytu

```sh
x hash md5 /etc/passwd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hash md5](/pl/mod/hash/md5.md) | Oblicz sumę kontrolną MD5 (128-bitowa, 32 znaki szesnastkowe) |
| [x hash sha1](/pl/mod/hash/sha1.md) | Oblicz sumę kontrolną SHA1 (160-bitowa, 40 znaki szesnastkowe) |
| [x hash sha256](/pl/mod/hash/sha256.md) | Oblicz sumę kontrolną SHA256 (256-bitowa, 64 znaki szesnastkowe) |
| [x hash sha384](/pl/mod/hash/sha384.md) | Oblicz sumę kontrolną SHA384 (384-bitowa, 96 znaki szesnastkowe) |
| [x hash sha512](/pl/mod/hash/sha512.md) | Oblicz sumę kontrolną SHA512 (512-bitowa, 128 znaki szesnastkowe) |
| [x hash info](/pl/mod/hash/info.md) | Wypisz wszystkie typy sum dla pliku (MD5, SHA1, SHA256, SHA384, SHA512) |
| [x hash assert](/pl/mod/hash/assert.md) | Zweryfikuj sumę pliku względem oczekiwanej wartości (algorytm wykrywany automatycznie na podstawie długości). Zgodność lub niezgodność jest pokazywana w wyjściu dziennika. Zwraca 0 przy zgodności i 1 przy niezgodności. "verify" jest aliasem dla "assert". |
| [x hash match](/pl/mod/hash/match.md) | Po cichu porównaj sumę pliku z oczekiwaną wartością (dla skryptów). Zwraca 0 przy zgodności, 1 przy niezgodności, 2 gdy algorytm jest nieznany. Bez wyjścia. |
| [x hash speedup](/pl/mod/hash/speedup.md) | Zainstaluj narzędzia haszujące cosmo dla większej wydajności |
