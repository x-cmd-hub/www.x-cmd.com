---
url: /pl/mod/os.md
---
# x os

Wyświetla informacje o systemie operacyjnym, takie jak nazwa, architektura,

wersja, czas pracy, średnie obciążenie i inne. Zapewnia również skróty do

powiązanych modułów, takich jak hostname, endianowość CPU i path.


::: tip Warianty 'name_', 'arch_', 'uname_' i 'uptime_' zwracają wartości za pomocą
zmiennej x_ dla efektywnego pisania skryptów. Warianty 'getname_' i 'getarch_'

omijają pamięć podręczną.
:::

::: tip Obsługiwane parametry 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Spośród nich wsl sprawdza środowisko WSL (przez

WSL_INTEROP), termux terminal Termux na Androida, gitbash środowisko Git Bash

(przez MSYSTEM), a pozostałe są porównywane z nazwą systemu operacyjnego

(win obejmuje CYGWIN/MSYS/MINGW/Windows).
:::


## Przykłady

Przykład: wyświetl bieżącą nazwę systemu operacyjnego

```sh
x os name
```

Przykład: wyświetl bieżącą architekturę

```sh
x os arch
```

Test: Sprawdź, czy system to Linux (zwraca 0/1)

```sh
x os is linux
```

Test: Sprawdź, czy uruchomienie odbywa się w środowisku WSL

```sh
x os is wsl
```

Przykład: wyświetl czas pracy systemu

```sh
x os uptime
```

Przykład: wyświetl średnie obciążenie systemu

```sh
x os loadavg
```

Przykład: wyświetl informacje o wydaniu systemu operacyjnego

```sh
x os release
```

Przykład: wyświetl krótką nazwę hosta (przez moduł hostname)

```sh
x os hostname --short
```

Przykład: wyświetl endianowość systemu (przez moduł cpu)

```sh
x os endianness
```

Przykład: wyświetl zmienne PATH (przez moduł path)

```sh
x os path
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x os name](/pl/mod/os/name.md) | Wyświetl bieżącą nazwę systemu operacyjnego |
| [x os name_](/pl/mod/os/name_.md) | Zwróć nazwę systemu operacyjnego przez zmienną x_ (z pamięcią podręczną, do skryptów) |
| [x os getname_](/pl/mod/os/getname_.md) | Zwróć nazwę systemu operacyjnego przez zmienną x_ (bez pamięci podręcznej, bezpośrednie wykrywanie) |
| [x os arch](/pl/mod/os/arch.md) | Wyświetl bieżącą architekturę systemu |
| [x os arch_](/pl/mod/os/arch_.md) | Zwróć architekturę przez zmienną x_ (z pamięcią podręczną, do skryptów) |
| [x os getarch_](/pl/mod/os/getarch_.md) | Zwróć architekturę przez zmienną x_ (bez pamięci podręcznej, bezpośrednie wykrywanie) |
| [x os uname](/pl/mod/os/uname.md) | Wyświetl bieżącą wartość uname |
| [x os uname_](/pl/mod/os/uname_.md) | Zwróć uname przez zmienną x_ (z pamięcią podręczną, do skryptów) |
| [x os is](/pl/mod/os/is.md) | Sprawdź, czy system pasuje do określonego typu, zwraca 0 lub 1 |
| [x os lsname](/pl/mod/os/lsname.md) | Wyświetl wszystkie obsługiwane nazwy systemów operacyjnych |
| [x os lsarch](/pl/mod/os/lsarch.md) | Wyświetl wszystkie obsługiwane nazwy architektur |
| [x os lsuname](/pl/mod/os/lsuname.md) | Wyświetl wszystkie obsługiwane wartości uname |
| [x os release](/pl/mod/os/release.md) | Wyświetl szczegółowe informacje o wydaniu systemu |
| [x os rname](/pl/mod/os/rname.md) | Wyświetl nazwę wydania systemu |
| [x os uptime](/pl/mod/os/uptime.md) | Wyświetl czas pracy systemu w sekundach |
| [x os uptime_](/pl/mod/os/uptime_.md) | Zwróć sekundy pracy przez zmienną x_ (z pamięcią podręczną, do skryptów) |
| [x os loadavg](/pl/mod/os/loadavg.md) | Wyświetl średnie obciążenie systemu (1 min, 5 min, 15 min) |
| [x os hostname](/pl/mod/os/hostname.md) | Wyświetl nazwę hosta systemu (skrót do modułu hostname) |
| [x os path](/pl/mod/os/path.md) | Wyświetl zmienne środowiskowe PATH (skrót do modułu path) |
| [x os cpu](/pl/mod/os/cpu.md) | Wyświetl informacje o procesorze (skrót do modułu cpu) |
