---
url: /pl/mod/tmp.md
---
# x tmp

Narzędzie wieloplatformowe do zarządzania plikami i katalogami tymczasowymi.

Obsługuje pobieranie ścieżek tymczasowych, tworzenie plików/katalogów tymczasowych oraz ustawianie katalogu głównego tymczasowego.

Automatycznie rozpoznaje systemowy katalog tymczasowy ($TMPDIR), zapewniając zgodność między platformami.


::: tip Domyślnie używa zmiennej środowiskowej $TMPDIR systemu jako katalogu tymczasowego.
Użyj `x tmp root set <path>`, aby ustawić własny katalog główny tymczasowy.

Użyj `x tmp root` lub `x tmp root get`, aby wyświetlić bieżące ustawienie.



**Dla deweloperów**: Podkomendy z sufiksem `_` (path_, mkdir_, mkfile_, root_) to wewnętrzne

wersje o wysokiej wydajności, które zapisują wynik w zmiennej `x_` zamiast na stdout,

dzięki czemu można je ponownie używać w skryptach. Nie oferują pomocy ani uzupełniania, aby ograniczyć narzut.
:::


## Przykłady

Przykład: pobierz ścieżkę katalogu tymczasowego systemu

```sh
x tmp path
```

Przykład: pobierz pełną ścieżkę tymczasową dla podścieżki

```sh
x tmp path myapp/logs
```

Przykład: wyświetl bieżący katalog główny tymczasowy (domyślnie get)

```sh
x tmp root
```

Przykład: pobierz bieżący katalog główny tymczasowy

```sh
x tmp root get
```

Przykład: ustaw własny katalog główny tymczasowy

```sh
x tmp root set /var/tmp
```

Przykład: utwórz podkatalog w katalogu tymczasowym

```sh
x tmp mkdir mydir
```

Przykład: utwórz katalog tymczasowy z losowym sufiksem

```sh
x tmp mkdir --prefix myapp
```

Przykład: utwórz pusty plik w katalogu tymczasowym

```sh
x tmp mkfile myfile.txt
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tmp path](/pl/mod/tmp/path.md) | Pobierz ścieżkę katalogu tymczasowego, opcjonalnie z podścieżką |
| [x tmp mkfile](/pl/mod/tmp/mkfile.md) | Utwórz pusty plik w katalogu tymczasowym |
| [x tmp mkdir](/pl/mod/tmp/mkdir.md) | Utwórz tymczasowy podkatalog, użyj --prefix dla losowego sufiksu |
| [x tmp root](/pl/mod/tmp/root.md) | Zarządzanie katalogiem głównym tymczasowym (domyślnie get) |
