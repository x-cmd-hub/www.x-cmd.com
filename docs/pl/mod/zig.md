---
url: /pl/mod/zig.md
---
# x zig

Rozszerzenia poleceń Zig


::: tip
Uruchom `x zig help`, aby uzyskać pomoc dotyczącą natywnych poleceń Zig
:::


## Przykłady

Zainicjuj kompilację C

```sh
x zig initcc
```

Wypisz dostępne pakiety Zig

```sh
x zig pm la
```

Wyjście pliku build.zig.zon w formacie YAML

```sh
< build.zig.zon  x zig zon toyml
```

Przeformatuj kod Zig do postaci kanonicznej

```sh
x zig fmt path/to/file.zig
```

Skompiluj projekt w bieżącym katalogu

```sh
x zig build
```
## Opracowane pod v0.12



Ten moduł jest opracowany pod v0.12 i przestanie wspierać wcześniejsze wersje. Za tą decyzją stoi kilka czynników:


- W naszym praktycznym użyciu (głównie do kompilowania i instalowania bibliotek firm trzecich za pomocą Lua i LuaRocks) wersja v0.12 rozwiąże część błędów kompilacji w macOS obecnych w v0.11.
- Warto zauważyć, że między zig v0.11 a v0.12 występują różnice w interfejsie podpoleceń. Biorąc pod uwagę, że zig wciąż zmienia się bardzo szybko, a obecni użytkownicy zig zapewne szybko przejdą na v0.12, zdecydowanie wybraliśmy v0.12 jako cel projektowania.
- Zaobserwowaliśmy, że wiele projektów w zig bezpośrednio korzysta z wersji master zamiast stabilnych wydań.
- Sam Zig 0.12 wprowadza liczne nowe funkcje, których szczegóły znajdziesz w [zig pkg](/pl/pkg/zig.md).



Warto zauważyć, że choć moduł jest opracowany pod v0.12, x-cmd/pkg nadal oferuje pobieranie i instalowanie wersji v0.11, dzięki czemu użytkownicy mogą z niej korzystać bez przerwy:


```sh
x env use zig=v0.11.0
zig run hi.zig          # Użycie pozostaje bez zmian
```



## Cele i bieżący stan



Ten moduł jest wciąż na wczesnym etapie rozwoju i obecnie wykorzystuje bibliotekę x-cmd, aby wzbogacić zig w trzech następujących aspektach:


- Kod Zig można szybko wdrażać i uruchamiać:
  - Użytkownicy wystarczy uruchomią `x hi.zig`, aby wykonać pliki Zig.
  - Użytkownicy huba mogą bezpośrednio uruchamiać pliki Zig przechowywane na hubie za pomocą `x {username}:hi.zig`. Więcej o hubie znajdziesz w [hub](https://hub.x-cmd.com).
- Symulowanie środowiska kompilatora C za pomocą Zig: `x zig initcc`.
- Lepsza wizualizacja poleceń Zig:
  - `x zig zen`.
  - `x zig target`.



W miarę jak pogłębiamy nasze rozumienie Zig, będziemy wciąż wzbogacać jego możliwości, zapewniając deweloperom Zig lepsze doświadczenie pracy.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | Znajdź popularne pakiety Zig |
| [x zig zon](#x-zig-zon) | Wyjście pliku build.zig.zon w formacie YAML |
| [x zig target](#x-zig-target) | Wypisz dostępne cele kompilacji |
| [x zig initcc](#x-zig-initcc) | Zainicjuj kompilację C |
| [x zig zen](#x-zig-zen) | Wydrukuj Zen of Zig i wyjdź |
| [x zig help](#x-zig-help) | Wyświetl pomoc dla natywnych poleceń Zig |
| [x zig build](#x-zig-build) | Zbuduj projekt z pliku build.zig |
| [x zig fetch](#x-zig-fetch) | Skopiuj pakiet do globalnej pamięci podręcznej i wypisz jego hash |
| [x zig init](#x-zig-init) | Zainicjuj pakiet Zig w bieżącym katalogu |
| [x zig build-exe](#x-zig-build-exe) | Utwórz plik wykonywalny z plików źródłowych lub obiektowych |
| [x zig build-lib](#x-zig-build-lib) | Utwórz bibliotekę z plików źródłowych lub obiektowych |
| [x zig build-obj](#x-zig-build-obj) | Utwórz plik obiektowy z plików źródłowych lub obiektowych |
| [x zig test](#x-zig-test) | Utwórz i uruchom kompilację testową |
| [x zig run](#x-zig-run) | Utwórz plik wykonywalny i natychmiast go uruchom |
| [x zig ast-check](#x-zig-ast-check) | Szukaj prostych błędów kompilacji w dowolnym zestawie plików |
| [x zig fmt](#x-zig-fmt) | Przeformatuj kod źródłowy Zig do postaci kanonicznej |
| [x zig reduce](#x-zig-reduce) | Zminimalizuj zgłoszenie błędu |
| [x zig translate-c](#x-zig-translate-c) | Konwertuj kod C na kod Zig |
| [x zig ar](#x-zig-ar) | Używaj Zig jako w pełni działającego archiwizatora |
| [x zig cc](#x-zig-cc) | Używaj Zig jako w pełni działającego kompilatora C |
| [x zig c++](#x-zig-c) | Używaj Zig jako w pełni działającego kompilatora C++ |
| [x zig dlltool](#x-zig-dlltool) | Używaj Zig jako w pełni działającego dlltool.exe |
| [x zig lib](#x-zig-lib) | Używaj Zig jako w pełni działającego lib.exe |
| [x zig ranlib](#x-zig-ranlib) | Używaj Zig jako w pełni działającego ranlib |
| [x zig objcopy](#x-zig-objcopy) | Używaj Zig jako w pełni działającego objcopy |
| [x zig rc](#x-zig-rc) | Używaj Zig jako w pełni działającego rc.exe |
| [x zig env](#x-zig-env) | Wypisz ścieżkę lib, ścieżkę std, katalog pamięci podręcznej i wersję |
| [x zig std](#x-zig-std) | Wyświetl dokumentację biblioteki standardowej w przeglądarce |
| [x zig libc](#x-zig-libc) | Wyświetl natywny plik ścieżek libc lub zweryfikuj go |
| [x zig version](#x-zig-version) | Wypisz numer wersji i wyjdź |


### x zig pm

Znajdź popularne pakiety Zig


- **Przykłady**:

Wypisz dostępne pakiety Zig

```sh
x zig pm la
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | Wypisz dostępne pakiety |
| [x zig pm ls](#x-zig-pm-ls) | Wyświetl informacje o lokalnym pliku build.zig.zon |
| [x zig pm info](#x-zig-pm-info) | Wyświetl informacje o wskazanym pakiecie |
| [x zig pm lsv](#x-zig-pm-lsv) | Wypisz informacje o wersji wskazanego pakietu |


### x zig pm la

Wypisz dostępne pakiety


- **Użycie**:

```sh
x zig pm la [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-j`, `--json` | Wyjście w formacie JSON |
| `-c`, `--csv` | Wyjście w formacie CSV |
| `--app` | Interaktywnie wyświetl listę wszystkich dostępnych pakietów |


### x zig pm ls

Wyświetl informacje o lokalnym pliku build.zig.zon


- **Użycie**:

```sh
x zig pm ls
```

### x zig pm info

Wyświetl informacje o wskazanym pakiecie


- **Użycie**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa pakietu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-j`, `--json` | Wyjście w formacie JSON |
| `-y`, `--yml` | Wyjście w formacie YAML |


### x zig pm lsv

Wypisz informacje o wersji wskazanego pakietu


- **Użycie**:

```sh
x zig pm lsv
```

### x zig zon

Wyjście pliku build.zig.zon w formacie YAML


- **Przykłady**:

Wyjście pliku build.zig.zon w formacie YAML

```sh
< build.zig.zon  x zig zon toyml
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | Konwertuj do formatu JSON |
| [x zig zon toyml](#x-zig-zon-toyml) | Konwertuj do formatu YAML |


### x zig zon tojson

Konwertuj do formatu JSON


- **Użycie**:

```sh
x zig zon tojson
```

### x zig zon toyml

Konwertuj do formatu YAML


- **Użycie**:

```sh
x zig zon toyml
```

### x zig target

Wypisz dostępne cele kompilacji


- **Użycie**:

```sh
x zig target|targets [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--nv` | Wyświetl z interaktywnym interfejsem użytkownika |
| `--json` | Wyjście w formacie JSON |
| `--yml` | Wyjście w formacie YML |


### x zig initcc

Zainicjuj kompilację C


- **Użycie**:

```sh
x zig initcc
```

### x zig zen

Wydrukuj Zen of Zig i wyjdź


- **Użycie**:

```sh
x zig zen
```

### x zig help

Wyświetl pomoc dla natywnych poleceń Zig


- **Użycie**:

```sh
x zig help
```

### x zig build

Zbuduj projekt z pliku build.zig


- **Użycie**:

```sh
x zig build
```

### x zig fetch

Skopiuj pakiet do globalnej pamięci podręcznej i wypisz jego hash


- **Użycie**:

```sh
x zig fetch|f
```

### x zig init

Zainicjuj pakiet Zig w bieżącym katalogu


- **Użycie**:

```sh
x zig init
```

### x zig build-exe

Utwórz plik wykonywalny z plików źródłowych lub obiektowych


- **Użycie**:

```sh
x zig build-exe
```

### x zig build-lib

Utwórz bibliotekę z plików źródłowych lub obiektowych


- **Użycie**:

```sh
x zig build-lib
```

### x zig build-obj

Utwórz plik obiektowy z plików źródłowych lub obiektowych


- **Użycie**:

```sh
x zig build-obj
```

### x zig test

Utwórz i uruchom kompilację testową


- **Użycie**:

```sh
x zig test
```

### x zig run

Utwórz plik wykonywalny i natychmiast go uruchom


- **Użycie**:

```sh
x zig run
```

### x zig ast-check

Szukaj prostych błędów kompilacji w dowolnym zestawie plików


- **Użycie**:

```sh
x zig ast-check
```

### x zig fmt

Przeformatuj kod źródłowy Zig do postaci kanonicznej


- **Użycie**:

```sh
x zig fmt
```

### x zig reduce

Zminimalizuj zgłoszenie błędu


- **Użycie**:

```sh
x zig reduce
```

### x zig translate-c

Konwertuj kod C na kod Zig


- **Użycie**:

```sh
x zig translate-c
```

### x zig ar

Używaj Zig jako w pełni działającego archiwizatora


- **Użycie**:

```sh
x zig ar
```

### x zig cc

Używaj Zig jako w pełni działającego kompilatora C


- **Użycie**:

```sh
x zig cc
```

### x zig c++

Używaj Zig jako w pełni działającego kompilatora C++


- **Użycie**:

```sh
x zig c++
```

### x zig dlltool

Używaj Zig jako w pełni działającego dlltool.exe


- **Użycie**:

```sh
x zig dlltool
```

### x zig lib

Używaj Zig jako w pełni działającego lib.exe


- **Użycie**:

```sh
x zig lib
```

### x zig ranlib

Używaj Zig jako w pełni działającego ranlib


- **Użycie**:

```sh
x zig ranlib
```

### x zig objcopy

Używaj Zig jako w pełni działającego objcopy


- **Użycie**:

```sh
x zig objcopy
```

### x zig rc

Używaj Zig jako w pełni działającego rc.exe


- **Użycie**:

```sh
x zig rc
```

### x zig env

Wypisz ścieżkę lib, ścieżkę std, katalog pamięci podręcznej i wersję


- **Użycie**:

```sh
x zig env
```

### x zig std

Wyświetl dokumentację biblioteki standardowej w przeglądarce


- **Użycie**:

```sh
x zig std
```

### x zig libc

Wyświetl natywny plik ścieżek libc lub zweryfikuj go


- **Użycie**:

```sh
x zig libc
```

### x zig version

Wypisz numer wersji i wyjdź


- **Użycie**:

```sh
x zig version
```