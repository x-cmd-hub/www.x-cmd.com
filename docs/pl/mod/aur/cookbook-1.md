---
url: /pl/mod/aur/cookbook-1.md
---

# x aur - Twój asystent AUR dla Arch Linux

Arch Linux znany jest ze swojej filozofii „wydania kroczącego" i „współtworzonego przez społeczność", a AUR (Arch User Repository) jest sercem tej filozofii. AUR hostuje ogromną kolekcję pakietów współtworzonych przez społeczność, dzięki czemu użytkownicy łatwo dostają aplikacje, których nie ma w oficjalnych repozytoriach. Przeszukiwanie i przeglądanie pakietów AUR w terminalu wymaga jednak zwykle ręcznych zapytań oraz wklejania nazw pakietów — to uciążliwy proces.

`x aur` powstało po to, żeby rozwiązać ten problem. Daje użytkownikom Arch Linux płynny interfejs interaktywny, w połączeniu z `fzf` zapewniającym intuicyjne filtrowanie i wybieranie pakietów. Oferuje też funkcje takie jak oglądanie rankingu popularnych pakietów, dzięki którym szybko odkryjesz wysokiej jakości i popularne aplikacje.

## Szybki start: interaktywne wyszukiwanie pakietów AUR

Najczęstszym i najbardziej intuicyjnym sposobem użycia `x aur` jest uruchomienie polecenia, które otwiera interfejs interaktywny do wyszukiwania rozmytego pakietów.

```sh
# Uruchom interaktywny interfejs wyszukiwania
x aur
```

<!-- ![aur_app](/pl/image/mod/aur.1.webp) -->

To polecenie uruchamia interfejs fzf, pokazując listę pakietów po lewej, a informacje podglądu po prawej. Możesz wyszukiwać rozmycie, wpisując słowa kluczowe, wybierać pakiety strzałkami góra-dół i naciskać Enter, aby zatwierdzić wybór.

## Podgląd szczegółów pakietu

Jeśli znasz już nazwę pakietu, użyj podpolecenia `info`, aby zobaczyć szczegółowe informacje:

```sh
# Zobacz szczegóły dla x-cmd
x aur info x-cmd
```

<!-- ![aur_info](/pl/image/mod/aur.2.webp) -->

To polecenie wyświetla komplet informacji o pakiecie, w tym nazwę, wersję, opis, opiekuna, liczbę głosów, wskaźnik popularności, datę ostatniej aktualizacji i inne kluczowe dane. Pozwalają one ocenić, czy warto zainstalować dany pakiet.

## Przeglądanie list pakietów

Podpolecenie `ls` wypisuje pakiety w AUR, co jest wygodne przy oglądaniu hurtowym lub przetwarzaniu danych:

```sh
# Wyeksportuj w formacie TSV do łatwego przetwarzania w skryptach
x aur ls --tsv
```

<!-- ![aur_ls](/pl/image/mod/aur.3.webp) -->

Wyjście w formacie TSV świetnie nadaje się do analizy danych albo integracji z innymi narzędziami — wyniki możesz łatwo zaimportować do arkusza kalkulacyjnego lub dalej przetwarzać.

## Odkrywanie popularnych pakietów

Chcesz znaleźć najpopularniejsze aplikacje w AUR? Użyj podpolecenia `top`, aby zobaczyć ranking popularnych pakietów:

```sh
# Zobacz 1000 najpopularniejszych pakietów (domyślnie)
x aur top

# Zobacz top 200
x aur top 200
```

<!-- ![aur_top](/pl/image/mod/aur.4.webp) -->

Ta funkcja jest szczególnie przydatna do odkrywania wysokiej jakości aplikacji — na podstawie liczby głosów i popularności szybko znajdziesz pakiety cenione przez społeczność.

## Aktualizacja lokalnej bazy AUR

Aby wyniki wyszukiwania odzwierciedlały najnowszy stan AUR, możesz ręcznie zaktualizować lokalną bazę danych:

```sh
# Zaktualizuj listę pakietów AUR
x aur update
```

Przy pierwszym użyciu funkcji wyszukiwania `x aur` system automatycznie aktualizuje bazę danych. Kolejne użycia korzystają z lokalnej pamięci podręcznej. Uruchom to polecenie, jeśli chcesz ręcznie odświeżyć informacje o pakietach.

## Więcej informacji

Odwiedź naszą stronę główną, aby dowiedzieć się więcej: https://x-cmd.com/mod/aur
