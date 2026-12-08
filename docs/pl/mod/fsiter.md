---
url: /pl/mod/fsiter.md
---
# x fsiter

Przechodzi i przeszukuje pliki i katalogi z elastycznymi opcjami filtrowania.

Obsługuje przeszukiwanie w głąb, filtrowanie plików/folderów oraz obsługę plików ukrytych.

Zapewnia zarówno interaktywne listowanie, jak i funkcje zapytań przyjazne skryptom.



Domyślne zachowanie (bez podpolecenia) wyświetla elementy niewidoczne w bieżącym katalogu.


::: tip Opcje filtrowania dla --ls:
--file: Pokaż tylko pliki

--folder: Pokaż tylko katalogi

--hidden: Uwzględnij pliki ukryte (zaczynające się od .)

--hidden-only: Pokaż tylko pliki ukryte



Opcje można łączyć: --file --hidden pokazuje wszystkie pliki, także ukryte.



W skryptach używaj funkcji wewnętrznych, takich jak --file_, --dir1_ itp.
:::


## Przykłady

Przykład: Wypisz wszystkie niewidoczne elementy w bieżącym katalogu

```sh
x fsiter
```

Przykład: Wypisz elementy katalogu /tmp

```sh
x fsiter /tmp
```

Przykład: Jawnie wypisz zawartość katalogu

```sh
x fsiter --ls /home
```

Przykład: Wypisz tylko pliki (bez katalogów)

```sh
x fsiter --ls --file
```

Przykład: Wypisz tylko katalogi

```sh
x fsiter --ls --folder
```

Przykład: Wypisz wszystkie elementy, w tym pliki ukryte

```sh
x fsiter --ls --hidden
```

Przykład: Wypisz tylko pliki i katalogi ukryte

```sh
x fsiter --ls --hidden-only
```

Przykład: Wypisz wszystkie pliki, także ukryte

```sh
x fsiter --ls --file --hidden
```

Przykład: Wypisz wszystkie katalogi w /var, także ukryte

```sh
x fsiter --ls --folder --hidden /var
```

Przykład: Przejście DFS po /home/user, wypisuje każdy element (tylko dzieci bezpośrednie)

```sh
x fsiter --dfs /home/user 0 0 echo
```

Przykład: DFS z limitem głębokości (maxdepth=2, bieżący + 2 poziomy)

```sh
x fsiter --dfs /home/user 0 2 echo
```

Przykład: Policz liczbę elementów w /var/log

```sh
x fsiter --filecount /var/log
```

Przykład: Sprawdź, czy katalog jest pusty

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

Przykład: Sprawdź, czy w bieżącym katalogu istnieje plik pasujący do wzorca

```sh
x fsiter --exist .bashrc && echo "Found"
```

Przykład: Policz wszystkie pliki (w tym ukryte) w /etc

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

Przykład: DFS z limitem głębokości 1, wypisuje zawartość plików (katalog bieżący + podkatalogi)

```sh
x fsiter --dfs . 0 1 cat
```

Przykład: Wypisz ukryte pliki konfiguracyjne z limitem

```sh
x fsiter --ls --hidden ~/.config | head -20
```

Przykład: Policz pliki wykonywalne w /usr/bin

```sh
x fsiter --filecount /usr/bin
```

Przykład: Sprawdź i przetwórz pliki pasujące do wzorca

```sh
x fsiter --exist config && cat config*
```

Przykład: Wypisz pliki dziennika wraz ze szczegółami

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

Przykład: Oblicz MD5 wszystkich plików źródłowych

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

Przykład: Pobierz informacje o plikach z limitem głębokości (maxdepth=2)

```sh
x fsiter --dfs /home 0 2 stat
```

Przykład: Usuń katalog tylko wtedy, gdy jest pusty

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

Przykład: Policz ukryte katalogi

```sh
x fsiter --ls --folder --hidden | wc -l
```

Przykład: Zapisz liczbę plików do pliku

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

Przykład: Wypisz wszystkie pliki .sh w bieżącym katalogu

```sh
x fsiter --glob . "*.sh"
```

Przykład: Wypisz wszystkie pliki .conf w /etc

```sh
x fsiter --glob /etc "*.conf"
```

Przykład: Wypisz wszystkie pliki .c i .h

```sh
x fsiter --glob . "*.[ch]"
```

Przykład: Wypisz elementy zaczynające się od test_ w katalogu src

```sh
x fsiter --glob src "test_*"
```

Przykład: Usuń wszystkie pliki .log przy użyciu dopasowania glob

```sh
x fsiter --glob . "*.log" | xargs rm
```

Przykład: Wypisz zawartość katalogu cron/default/ (końcowe / pasuje tylko do katalogów)

```sh
x fsiter --glob . "cron/default/"
```

Przykład: Glob wielopoziomowy - znajdź crontab.tsv w dowolnym podkatalogu job

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

Przykład: Glob wielopoziomowy - znajdź crontab.tsv dwa poziomy głęboko w dowolnej ścieżce

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fsiter --ls](/pl/mod/fsiter/--ls.md) | Wypisz zawartość katalogu z opcjami filtrowania (domyślnie, gdy nie podano podpolecenia) |
| [x fsiter --dfs](/pl/mod/fsiter/--dfs.md) | Przeszukiwanie drzewa katalogów w głąb |
| [x fsiter --filecount](/pl/mod/fsiter/--filecount.md) | Policz liczbę elementów w katalogu |
| [x fsiter --dirempty](/pl/mod/fsiter/--dirempty.md) | Sprawdź, czy katalog jest pusty (zwraca 0, jeśli pusty, w przeciwnym razie 1) |
| [x fsiter --exist](/pl/mod/fsiter/--exist.md) | Sprawdź, czy w bieżącym katalogu istnieje plik lub katalog pasujący do wzorca |
| [x fsiter --count_](/pl/mod/fsiter/--count_.md) | Zwróć liczbę pasujących plików przez zmienną x_ (szuka *pattern* w bieżącym katalogu) |
| [x fsiter --glob](/pl/mod/fsiter/--glob.md) | Wypisz elementy pasujące do wzorca glob w wskazanym katalogu |
| [x fsiter --file_](/pl/mod/fsiter/--file_.md) | [Skrypt] Pobierz wszystkie pliki (oddzielone znakami nowej linii, przez x_) |
| [x fsiter --file1_](/pl/mod/fsiter/--file1_.md) | [Skrypt] Pobierz tylko pierwszy plik (przez x_) |
| [x fsiter --file01_](/pl/mod/fsiter/--file01_.md) | [Skrypt] Pobierz plik tylko wtedy, gdy istnieje dokładnie jeden (przez x_) |
| [x fsiter --dir_](/pl/mod/fsiter/--dir_.md) | [Skrypt] Pobierz wszystkie katalogi (oddzielone znakami nowej linii, przez x_) |
| [x fsiter --dir1_](/pl/mod/fsiter/--dir1_.md) | [Skrypt] Pobierz tylko pierwszy katalog (przez x_) |
| [x fsiter --dir01_](/pl/mod/fsiter/--dir01_.md) | [Skrypt] Pobierz katalog tylko wtedy, gdy istnieje dokładnie jeden (przez x_) |
