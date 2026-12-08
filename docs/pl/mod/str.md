---
url: /pl/mod/str.md
---
# x str

Wydajny moduł do manipulacji ciągami znaków oferujący bogaty zestaw operacji.

Obsługuje zmianę wielkości liter, przycinanie, dzielenie, zastępowanie,

kodowanie/dekodowanie, obliczanie skrótów itp.

Moduł niskopoziomowy; pomoc na poziomie podpoleceń nie jest obsługiwana.


::: tip To jest niskopoziomowy moduł o wysokiej wydajności; wszystkie przykłady TLDR znajdują się na najwyższym poziomie.
Obsługuje zarówno dane z potoku, jak i argumenty.
:::

::: info Rodzina `split` używa `eval`, aby zapisać wyniki z powrotem do tablicy
powłoki po stronie wywołującego, więc działa tylko w bash/zsh — nie w

powłokach bez składni tablic (np. dash/sh).

Wymagana postać:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

Ostatni argument to nazwa tablicy docelowej; forma here-string jest

zalecana dla spójnego zachowania w różnych powłokach.
:::


## Przykłady

Przykład: zamień ciąg znaków na wielkie litery

```sh
x str upper hello
```

Przykład: zamień ciąg znaków na małe litery przez potok

```sh
echo "Hello World" | x str lower
```

Przykład: usuń białe znaki z obu końców

```sh
x str trim "  hello  "
```

Przykład: usuń wiodące białe znaki

```sh
x str triml "  hello"
```

Przykład: usuń końcowe białe znaki

```sh
x str trimr "hello  "
```

Przykład: wycinek od indeksu 1 do 3 (wynik: bc)

```sh
x str slice abcdef 1:3
```

Przykład: wycinek bez ostatniego znaku (wynik: abcde)

```sh
x str slice abcdef 0:-1
```

Przykład: wycinek bez dwóch ostatnich znaków (wynik: abcd)

```sh
x str slice abcdef 0:-2
```

Przykład: wycinek od indeksu 2 do końca (wynik: cdef)

```sh
x str slice abcdef 2:
```

Przykład: wycinek od początku do indeksu 3 (wynik: abc)

```sh
x str slice abcdef :3
```

Przykład: wycinek trzech ostatnich znaków (wynik: def)

```sh
x str slice abcdef -3:
```

Przykład: wycinek od -5 do -2 (wynik: bcd)

```sh
x str slice abcdef -5:-2
```

Przykład: wyodrębnij 3 znaki od indeksu 2, styl C (wynik: cde)

```sh
x str substr abcdef 2 3
```

Przykład: podziel za pomocą here-string, wyniki trafią do tablicy arr

```sh
x str split "," arr <<<a,b,c
```

Przykład: podziel, a następnie wypisz każdy element tablicy

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

Przykład: podziel po dwukropku i wypisz każdy segment w osobnym wierszu

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

Przykład: zastąp pierwsze wystąpienie

```sh
x str replace "hello world" world bash
```

Przykład: zastąp wszystkie wystąpienia

```sh
x str replace_all "a,b,a" a x
```

Przykład: połącz ciągi znaków przecinkiem

```sh
x str join "," a b c
```

Przykład: oblicz długość ciągu znaków

```sh
x str len hello
```

Przykład: sprawdź, czy ciąg znaków zaczyna się od 'he'

```sh
x str startswith "hello" "he"
```

Przykład: sprawdź, czy ciąg znaków kończy się na 'lo'

```sh
x str endswith "hello" "lo"
```

Przykład: kodowanie Base64

```sh
x str base64 hello
```

Przykład: dekodowanie Base64

```sh
x str unbase64 aGVsbG8=
```

Przykład: oblicz skrót MD5

```sh
x str md5 hello
```

Przykład: oblicz skrót SHA256

```sh
x str sha256 hello
```

Przykład: przekonwertuj zakończenia wierszy DOS na Unix

```sh
x str dos2unix file.txt
```

Przykład: przekonwertuj zakończenia wierszy Unix na DOS

```sh
x str unix2dos file.txt
```

Przykład: powtórz znak 10 razy

```sh
x str repeat "*" 10
```

Przykład: znajdź indeks podciągu

```sh
x str indexof "hello world" world
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x str upper](/pl/mod/str/upper.md) | Zamień ciąg znaków na wielkie litery |
| [x str lower](/pl/mod/str/lower.md) | Zamień ciąg znaków na małe litery |
| [x str trim](/pl/mod/str/trim.md) | Usuń białe znaki z obu końców |
| [x str triml](/pl/mod/str/triml.md) | Usuń wiodące białe znaki |
| [x str trimr](/pl/mod/str/trimr.md) | Usuń końcowe białe znaki |
| [x str split](/pl/mod/str/split.md) | Podziel ciąg znaków według separatora |
| [x str replace](/pl/mod/str/replace.md) | Zastąp pierwsze wystąpienie podciągu |
| [x str replace_all](/pl/mod/str/replace_all.md) | Zastąp wszystkie wystąpienia podciągu |
| [x str md5](/pl/mod/str/md5.md) | Oblicz skrót MD5 |
| [x str sha256](/pl/mod/str/sha256.md) | Oblicz skrót SHA256 |
| [x str base64](/pl/mod/str/base64.md) | Kodowanie Base64 |
| [x str unbase64](/pl/mod/str/unbase64.md) | Dekodowanie Base64 |
| [x str join](/pl/mod/str/join.md) | Połącz ciągi znaków separatorem |
| [x str len](/pl/mod/str/len.md) | Oblicz długość ciągu znaków |
| [x str slice](/pl/mod/str/slice.md) | Wyodrębnij podciąg (indeksowanie od 0). Dwa style:
- slice: styl Pythona z początkiem:końcem oddzielonym dwukropkiem (np. 1:3, 0:-1), indeksy ujemne liczą się od końca
- substr: styl C z pozycją początkową i długością (np. substr str 2 3) |
| [x str startswith](/pl/mod/str/startswith.md) | Sprawdź, czy ciąg znaków zaczyna się od określonego przedrostka |
| [x str endswith](/pl/mod/str/endswith.md) | Sprawdź, czy ciąg znaków kończy się określonym przyrostkiem |
| [x str indexof](/pl/mod/str/indexof.md) | Znajdź indeks podciągu w ciągu znaków |
| [x str repeat](/pl/mod/str/repeat.md) | Powtórz ciąg znaków określoną liczbę razy |
| [x str work](/pl/mod/str/work.md) | Framework do przetwarzania wsadowego ciągów znaków |
| [x str ml](/pl/mod/str/ml.md) | Przetwarzanie tekstu wielowierszowego (zawijanie, przycinanie itd.) |
| [x str regex](/pl/mod/str/regex.md) | Dopasowanie wyrażeniem regularnym |
| [x str dos2unix](/pl/mod/str/dos2unix.md) | Przekonwertuj zakończenia wierszy DOS/Windows na Unix |
| [x str unix2dos](/pl/mod/str/unix2dos.md) | Przekonwertuj zakończenia wierszy Unix na DOS/Windows |
