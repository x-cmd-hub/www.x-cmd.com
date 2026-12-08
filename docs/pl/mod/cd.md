---
url: /pl/mod/cd.md
---
# x cd

Ten moduł to ulepszona wersja polecenia `cd` zaimplementowana przy użyciu Posix shell, awk i find.


::: tip
Środowisko interaktywne ma domyślnie ustawiony alias `alias c='x cd'`
:::


## Przykłady

Zmień katalog, co jest równoważne poleceniu `cd ~/.x-cmd.root`

```sh
c ~/.x-cmd.root
```

Przejdź do katalogu /bin, wypisz jego zawartość, a następnie wróć do katalogu początkowego.

```sh
c /bin ls
```

Powrót do poprzedniego katalogu, co jest równoważne poleceniu `cd -`

```sh
c -
```

Otwórz aplikację interaktywną, wyszukaj ścieżkę w historii i przejdź do niej, co jest równoważne poleceniu `c ,`

```sh
c
```

Znajdź w historii ścieżki pasujące do słowa kluczowego i przejdź do nich

```sh
c ,[keyword]
```

Powrót do katalogu nadrzędnego pasującego do słowa kluczowego

```sh
c -b [keyword]
```

Znajdź i przejdź do podkatalogu pasującego do słowa kluczowego

```sh
c -f [keyword]
```

Używanie aliasów ścieżek

```sh
c :<relm name>/src
```

Wypisz skonfigurowane aliasy ścieżek

```sh
c -r ls
```

Uruchom polecenie `ls -lah` we wskazanym katalogu (bez zmiany bieżącego katalogu).

```sh
c ~/.x-cmd.root ls -lah
```

Interaktywnie otwórz katalog nadrzędny i wybierz miejsce przejścia

```sh
c ...
```

System obsługuje skróty ścieżek. Możesz wyszukiwać ścieżki w formacie `/u[word]/b[word]`, a system przekieruje Cię odpowiednio.

```sh
c /u/b
```
## Introduction



`x cd` ma rozbudować polecenie `cd`, czyli jest **ulepszoną wersją polecenia `cd`**. Zaimplementowane w powłoce Posix i awk, daje wygodniejsze przełączanie ścieżek oraz potężne funkcje zaawansowane, takie jak szybkie znajdowanie często używanych katalogów z historii, ustawianie aliasów ścieżek dla typowych katalogów i nie tylko. Zależy wyłącznie od `grep` i `find`, więc działa w pełni nawet w minimalistycznym środowisku busybox.



:::info

Ponieważ `cd` używamy bardzo często, po załadowaniu x-cmd ustawiany jest alias `alias c='x cd'`, więc użytkownik wpisuje tylko `c` zamiast `x cd`.

:::



## Pięć ulepszeń nawigacji po ścieżkach



### 1. Katalogi z historii — katalogi często używane


- W środowisku interaktywnym (poza wykonywaniem skryptów) moduł `cd` zapisuje Twoje katalogi z historii i na tej podstawie podpowiada szybkie skoki.
- Samo uruchomienie polecenia `c` otwiera interaktywną listę katalogów z historii, dzięki czemu wybór katalogu jest łatwy i wygodny.
- Lista katalogów z historii jest przechowywana lokalnie i **domyślnie zapisuje tylko 500 ostatnich unikatowych katalogów** — w praktyce 500 wpisów w zupełności wystarcza do codziennego użycia (mi wystarczyłoby nawet 300). Zbyt liczne wpisy mogłyby negatywnie wpłynąć na wrażenia interaktywne i szybkość.
- `c ,{keyword}` pozwala wyszukać w ostatniej historii katalog zawierający `{keyword}`. Jeśli dopasowany jest tylko jeden katalog, od razu do niego przeskoczysz; jeśli kilka — moduł `cd` pokaże interaktywną listę katalogów z historii do wyboru.



### 2. Relm — aliasy katalogów


- `c --relm set {alias} {directory}`: pozwala ustawić alias dla wskazanego katalogu, aby szybko do niego przechodzić.
- `c :{alias}`: przechodzi do katalogu powiązanego z aliasem. Moduł `cd` określa katalog z aliasem jako **relm**, co pozwala przeskoczyć do **relm** albo do podkatalogów w jego obrębie, na przykład `c :desk/src` przechodzi do katalogu src na pulpicie bieżącego użytkownika.


- Na podstawie cech systemu moduł `cd` udostępnia już aliasy dla typowych katalogów, takie jak:
  - `c :desk`: katalog pulpitu bieżącego użytkownika;
  - `c :down`: katalog pobierania użytkownika;
  - `c :`: katalog, w którym powłoka wczytała x-cmd — przydatny w terminalach IDE; na przykład jeśli otworzysz terminal w VS Code, zainicjuje się w katalogu głównym projektu, dzięki czemu możesz do niego szybko wrócić przez `c :`;
  - `c :git`: jeśli bieżący katalog znajduje się w folderze zarządzanym przez git, przechodzi do katalogu głównego .git;
  - i wiele innych, które użytkownik może zobaczyć poleceniem `c --relm`.



### 3. Nawigacja wstecz — Backward


- `c -b [keyword]`: służy do powrotu do katalogu nadrzędnego. Podobnie jak polecenie `c ,{keyword}`, ale ogranicza zakres skoku do wszystkich katalogów nadrzędnych bieżącego katalogu — przydaje się, gdy ścieżka bieżącego katalogu jest długa i trudna do rozpoznania.
- `c ...`: bardziej interaktywna wersja polecenia `c -b`, z dodatkową funkcją podglądu katalogów.
- `c .../{keyword}`: alias polecenia `c -b [keyword]`.



### 4. Funkcje eksperymentalne


1. **Eksploracja w głąb**:
    - **Zakres**: wszystkie podkatalogi bieżącego katalogu i dwóch kolejnych poziomów.
    - **Powód statusu eksperymentalnego**: ta funkcja opiera się na `find`, co może powodować opóźnienia przy interaktywnym użyciu, gdy w katalogu jest dużo plików. Dlatego `maxdepth` dla `find` ustawiono na 3. Dalsze optymalizacje pojawią się w przyszłych aktualizacjach modułu `cd`.




2. **Eksploracja przez skróty**:
    - **Pojęcie**: możesz używać skrótów ścieżek, takich jak `c /u/b`, `c /usr/b` czy `c /u/bin`, aby przeskoczyć do katalogu `/usr/bin`.
    - **Przebieg**: dla polecenia `c /u/b`, jeśli nie znaleziono ścieżki `/u/b`, moduł `cd` wyszuka ścieżki w rodzaju `/u[word]/b[word]` (na przykład `/usr/bin`). Jeśli dopasowana jest tylko jedna ścieżka, od razu do niej przeskoczysz; jeśli kilka — moduł pokaże interaktywną listę do wyboru.


3. **Uruchamianie poleceń lub skryptów we wskazanym katalogu**:
    - **Pojęcie**: szybkie uruchamianie poleceń lub skryptów we wskazanym katalogu, bez zmiany bieżącego katalogu.
    - Format polecenia: `c {folder} [command]` lub `c [option] [,|:][keyword] [command]`, na przykład:
      - `c ~/.x-cmd.root ls -lah`: równoważne poleceniu `( cd "~/.x-cmd.root"; ls -lah)`.
      - `c :work vim .`: wygodnie pozwala otworzyć często używany katalog roboczy w `vim`.



### 5. O sortowaniu katalogów z historii: LRU zamiast LFU



Krótko: moduł `cd` zakłada, że katalogi z historii są używane często, i stosuje strategię **LRU (Least Recently Used)**, zapisując wpisy wyłącznie przy zmianie katalogu poleceniami `x cd` lub `c`, oraz przechowując do 500 wpisów do generowania listy podpowiedzi.



W odróżnieniu od `z` i `autojump` moduł `cd` nie sortuje według częstotliwości (popularności), opiera się wyłącznie na niedawnym użyciu. Główne powody:
1. Filozofia projektu:
    1. Jeśli dopasowanych jest kilka wyników, użytkownik powinien doprecyzować kryteria wyszukiwania, aby odfiltrować wynik docelowy, zamiast obliczać go albo zgadywać.
    2. Uważamy, że przedstawienie kilku wyników obok siebie, gdy kolejność nie jest istotna, nie jest gorsze od sortowania według „czasu ostatniego użycia" zamiast według „częstotliwości użycia".
2. Względy wydajnościowe:
    1. **Nie chcemy wprowadzać zbyt dużej złożoności obliczeniowej**; moduł `cd` powinien **dobrze działać w środowiskach o ograniczonej mocy obliczeniowej**.
    2. Obecna **strategia LRU wymaga bardzo niewielkich obliczeń**.
3. Nie jesteśmy pewni, czy warto wprowadzać bardziej złożone indeksowanie plików zewnętrznych (zależności od plików) i projekt (dodatkowe błędy), a co ważniejsze, wiąże się to z kwestiami prywatności.
4. Obecnie nie jesteśmy w stanie jednoznacznie określić ostatecznego pozycjonowania modułu `cd` ani tego, czy bardziej zaawansowane strategie sortowania przyniosłyby korzyść, dlatego wolimy prostszą i bardziej niezawodną implementację.



Wierzymy, że połączenie historii, strategii LRU i interaktywnego wyszukiwania da zadowalające rezultaty. Zespół x-cmd będzie jednak nadal uważnie analizował rzeczywiste scenariusze użycia i eksplorował bardziej przyjazne projekty w przyszłości.

## Użycie

```sh
x cd [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka katalogu |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cd -b](/pl/mod/cd/-b.md) | Powrót do katalogu nadrzędnego |
| [x cd -f](/pl/mod/cd/-f.md) | Znajdź i przejdź do podkatalogu |
| [x cd --history](/pl/mod/cd/--history.md) | Zarządzanie historią |
| [x cd --relm](/pl/mod/cd/--relm.md) | Zarządzanie relm |
