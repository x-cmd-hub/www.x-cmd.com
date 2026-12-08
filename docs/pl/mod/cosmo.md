---
url: /pl/mod/cosmo.md
---
# x cosmo

Zestaw aplikacji cosmo odnosi się do narzędzi oprogramowania skompilowanych za pomocą biblioteki C Cosmopolitan. Cosmopolitan to projekt open source opracowany przez Justine Tunney, którego celem jest kompilowanie programów w C/C++ do uniwersalnych plików binarnych zdolnych działać w różnych systemach operacyjnych, takich jak Windows, Linux i macOS, bez potrzeby korzystania z maszyn wirtualnych lub interpreterów.

Więcej informacji o projekcie Cosmopolitan znajdziesz na stronie https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" domyślnie używa loadera APE (automatycznie pobieranego przy pierwszym użyciu) do uruchomienia pliku binarnego, co jest odpowiednikiem "x cosmo --aperun &lt;bin&gt;".
:::


## Przykłady

Interaktywny wybór programu do użycia

```sh
x cosmo
```

Użyj lua z cosmo

```sh
x cosmo lua
```

Zainstaluj lua w określonym katalogu

```sh
x cosmo -i lua <target directory>
```

Użyj TUI, aby wybrać katalog z listy katalogów w bieżącej zmiennej PATH i zainstalować `make` w tym katalogu

```sh
x cosmo -i make
```
## Wprowadzenie



Moduł cosmo ma pomóc użytkownikom szybko instalować i korzystać z plików binarnych zbudowanych z użyciem [Cosmopolitan Libc](https://github.com/jart/cosmopolitan).



:::info

Cosmopolitan Libc czyni z C językem „skompiluj raz, uruchom wszędzie", jak Java — z tą różnicą, że nie wymaga interpretera ani maszyny wirtualnej.

Zamiast tego przekształca standardowy GCC i Clang, aby generowały format poliglotyczny zatwierdzony przez POSIX, działający natywnie na Linux + Mac + Windows + FreeBSD OpenBSD + NetBSD + BIOS, z najlepszą możliwą wydajnością i najmniejszym możliwym rozmiarem.

Stworzyła go legendarna programistka [Justin Tunney](https://justine.lol/). Spójrz na jej dzieła, potężne i budzące rozpacz!

:::



Domyślnie moduł używa loadera APE cosmo do uruchamiania plików binarnych:


- unika problemów przy starcie, które pojawiają się przy bezpośrednim uruchamianiu binariów cosmo w środowiskach takich jak WINE i WSL
- ta metoda startuje szybciej



Ponadto moduł zapewnia również:


- Interaktywny interfejs: wpisz x cosmo, aby wyświetlić wszystkie binaria cosmo na interaktywnej liście, co ułatwia wyszukiwanie i ogranicza pomyłki we wpisywaniu.
- Instalację globalną: użytkownik może użyć polecenia x cosmo -i, aby zainstalować plik binarny do katalogu /usr/bin bez wskazywania loadera do wykonania.
- Integrację z modułami: niektóre moduły x-cmd mają wbudowane binaria cosmo. Na przykład użytkownik może użyć `x make` i `x qjs`, aby korzystać z binariów cosmo make i qjs.

## Użycie

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa aplikacji |
| `#2` | argument programu |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cosmo use](/pl/mod/cosmo/use.md) | Zainstaluj narzędzie w globalnym środowisku bieżącego użytkownika |
| [x cosmo unuse](/pl/mod/cosmo/unuse.md) | Anuluj użycie określonego programu w środowisku globalnym |
| [x cosmo --install](/pl/mod/cosmo/--install.md) | Zainstaluj aplikację w określonym katalogu |
| [x cosmo --ape](/pl/mod/cosmo/--ape.md) | Użyj i zarejestruj loader APE |
| [x cosmo --run](/pl/mod/cosmo/--run.md) | Uruchom określoną aplikację z serii cosmo |
| [x cosmo --add](/pl/mod/cosmo/--add.md) | Zainstaluj i wdroż określoną aplikację |
| [x cosmo --ll](/pl/mod/cosmo/--ll.md) | Wypisz wszystkie dostępne aplikacje |
| [x cosmo --ls](/pl/mod/cosmo/--ls.md) | Wypisz aplikacje w trybie interaktywnym |
| [x cosmo --which](/pl/mod/cosmo/--which.md) | Pobierz ścieżkę instalacji określonej aplikacji |
| [x cosmo --author](/pl/mod/cosmo/--author.md) | Wyświetl więcej informacji o autorach Cosmopolitan |
