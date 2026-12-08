---
url: /pl/mod/is.md
---
# x is

Narzędzie do sprawdzania wartości pod kątem spełniania oczekiwanych warunków.

Obsługuje zbiorcze sprawdzanie wielu wartości i zwraca sukces tylko wtedy, gdy wszystkie przejdą.


::: tip Najlepsze praktyki:
1. zbiorcze sprawdzanie wartości: 'x is int 1 2 3 4 5'
2. sprawdzanie niezdefiniowanych zmiennych: 'x is unset VAR1 VAR2'
3. sprawdzanie, który plik jest najnowszy: 'x is newest target src/* lib/*'
:::


## Przykłady

Sprawdzanie liczb całkowitych: zbiorczo potwierdzić, że wartości są całkowite

```sh
x is int 42 100 -5 0
```

Sprawdzanie liczb zmiennoprzecinkowych: zbiorczo potwierdzić, że wartości są dziesiętne

```sh
x is float 3.14 -2.5 .5
```

Sprawdzanie wartości dodatnich: zbiorczo potwierdzić, że wartości są ≥0

```sh
x is positive 1 10 100
```

Sprawdzanie wartości ujemnych: zbiorczo potwierdzić, że wartości są &lt;0

```sh
x is negative -1 -10 -100
```

Sprawdzanie zakresu: potwierdzić, że wartości mieszczą się w [1,100]

```sh
x is minmax 1 100 50 75
```

Równość: sprawdź, czy wszystkie wartości są równe

```sh
x is eq "a" "a" "a"
```

Członkostwo: sprawdź, czy wartość znajduje się na liście kandydatów

```sh
x is within "ok" pending success failed
```

Lista rozdzielana: sprawdź członkostwo na liście rozdzielonej przecinkami

```sh
x is in "b" "a,b,c,d"
```

Sprawdzanie IP: potwierdzić, że wartości to adresy IPv4

```sh
x is ip 192.168.1.1 10.0.0.1
```

Wiek pliku: sprawdź, czy plik jest nowszy niż dopasowania

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

Wiek pliku: sprawdź, czy plik jest starszy niż dopasowania

```sh
x is oldest cache.txt /tmp/*.tmp
```

Sprawdzanie zmiennych: potwierdzić, że zmienne nie są ustawione

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interaktywny: sprawdź, czy działa sesja interaktywna

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: sprawdź, czy działa w Podsystemie Windows dla Linuksa

```sh
x is wsl && echo "In WSL"
```

Termux: sprawdź, czy działa w terminalu Termux na Androidzie

```sh
x is termux && echo "In Termux"
```

Przydatność: sprawdź, czy środowisko obsługuje funkcje advise

```sh
x is suitable_advise_env && x advise enable
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x is int](/pl/mod/is/int.md) | Sprawdź, czy wartość jest całkowita. Obsługuje sprawdzanie zbiorcze, wszystkie muszą przejść |
| [x is float](/pl/mod/is/float.md) | Sprawdź, czy wartość jest dziesiętna (musi zawierać kropkę). Obsługa zbiorcza |
| [x is positive](/pl/mod/is/positive.md) | Sprawdź, czy wartość jest dodatnią liczbą całkowitą (≥0). Obsługuje sprawdzanie zbiorcze |
| [x is negative](/pl/mod/is/negative.md) | Sprawdź, czy wartość jest ujemną liczbą całkowitą (&lt;0). Obsługuje sprawdzanie zbiorcze |
| [x is minmax](/pl/mod/is/minmax.md) | Sprawdź, czy wartość mieści się w zakresie [min,max]. Format: x is minmax MIN MAX VALUE... |
| [x is eq](/pl/mod/is/eq.md) | Sprawdź, czy wiele wartości jest równych. Bez argumentów czyta ze stdin |
| [x is within](/pl/mod/is/within.md) | Sprawdź, czy pierwsza wartość znajduje się na poniższej liście kandydatów |
| [x is in](/pl/mod/is/in.md) | Sprawdź członkostwo na liście rozdzielanej, domyślnie przecinkiem. Separator podaje się sufiksem: in-, in_, in:, in/, in&#124; dla -, _, :, /, &#124;. Np.: x is in a a,b,c |
| [x is ip](/pl/mod/is/ip.md) | Sprawdź, czy wartość jest adresem IPv4. Obsługuje sprawdzanie zbiorcze |
| [x is newest](/pl/mod/is/newest.md) | Sprawdź, czy pierwszy plik jest nowszy niż pozostałe. Obsługuje symbole wieloznaczne |
| [x is oldest](/pl/mod/is/oldest.md) | Sprawdź, czy pierwszy plik jest starszy niż pozostałe. Obsługuje symbole wieloznaczne |
| [x is unset](/pl/mod/is/unset.md) | Sprawdź, czy zmienna nie jest ustawiona. Obsługuje zbiorcze sprawdzanie wielu zmiennych |
| [x is interactive](/pl/mod/is/interactive.md) | Sprawdź, czy bieżąca sesja jest interaktywna (sprawdza PS1 lub czy $- zawiera i) |
| [x is interactive_tty](/pl/mod/is/interactive_tty.md) | Sprawdź, czy stdin jest interaktywnym TTY ([ -t 0 ]) |
| [x is interactiveshell](/pl/mod/is/interactiveshell.md) | Sprawdź, czy bieżąca powłoka jest interaktywna (sprawdza, czy $- zawiera i) |
| [x is repl](/pl/mod/is/repl.md) | Sprawdź, czy jesteśmy w trybie REPL (sprawdza $___X_CMD_REPL) |
| [x is stdout2tty](/pl/mod/is/stdout2tty.md) | Sprawdź, czy stdout jest połączony z TTY ([ -t 1 ]) |
| [x is wsl](/pl/mod/is/wsl.md) | Sprawdź, czy działa w WSL (sprawdza uname -r i /proc/version) |
| [x is cygwin](/pl/mod/is/cygwin.md) | Sprawdź, czy działa w Cygwin (sprawdza OSTYPE i uname -o) |
| [x is msys](/pl/mod/is/msys.md) | Sprawdź, czy działa w środowisku MSYS/MinGW |
| [x is gitbash](/pl/mod/is/gitbash.md) | Sprawdź, czy działa w Git Bash (na podstawie MSYS + zmiennych specyficznych dla Gita) |
| [x is termux](/pl/mod/is/termux.md) | Sprawdź, czy działa w Termux (sprawdza PREFIX i /data/data/com.termux) |
| [x is ish](/pl/mod/is/ish.md) | Sprawdź, czy działa w iSH (Alpine Linux na iOS) |
| [x is suitable_pkg](/pl/mod/is/suitable_pkg.md) | Sprawdź, czy środowisko nadaje się do instalowania pakietów |
| [x is suitable_advise_env](/pl/mod/is/suitable_advise_env.md) | Sprawdź, czy środowisko obsługuje advise (wymaga interactive+TTY+TERM) |
| [x is suitable_advise_repl](/pl/mod/is/suitable_advise_repl.md) | Sprawdź, czy środowisko obsługuje funkcje advise REPL |
