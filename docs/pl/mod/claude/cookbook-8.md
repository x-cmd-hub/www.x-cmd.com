---
url: /pl/mod/claude/cookbook-8.md
---

# Narzędzie do zarządzania sesjami Claude Code - x claude session, interaktywny przegląd i sprzątanie historii

Wraz z częstszym korzystaniem z Claude Code lokalnie kumuluje się duża liczba plików z historią sesji. Te archiwa często wypełniają znaczna ilość bezużytecznych danych, takich jak puste sesje, tymczasowe sesje zawierające jedno zdanie testowe, a nawet wrażliwe informacje o projekcie, których nie należy przechowywać. Co więcej, te zduplikowane dane nie tylko zajmują miejsce, ale też utrudniają korzystanie z polecenia `resume` do przywracania pracy, a ręczne potwierdzanie i usuwanie plików po jednym jest zbyt uciążliwe.

`x claude sess` odpowiada na to, udostępniając komplet narzędzi, które pomagają szybko przejrzeć historię przez **interaktywny interfejs FZF**, oraz wygodne mechanizmy sprzątania, dzięki którym środowisko deweloperskie pozostaje czyste.

## Główna zaleta: interaktywny podgląd FZF

`x claude sess` integruje terminalową aplikację FZF, pozwalając przeglądać rozmowy w interaktywnym interfejsie i intuicyjnie widzieć, kiedy odbyła się dana sesja, do jakich projektów należy i jakie ma treść.

**To najlepsze narzędzie do odpowiedzi na pytanie „co Claude zmienił mi w zeszłym tygodniu?"**

![1](/pl/image/mod/claude.6_1.webp)

Uruchom poniższe polecenie:

```bash
x claude sess
```

Po znalezieniu szukanej sesji wystarczy ją zaznaczyć i nacisnąć Enter, aby otworzyć menu operacji. Szybko wykonasz poniższe czynności bez zapamiętywania złożonych parametrów poleceń:

![2](/pl/image/mod/claude.6_2.webp)

- Wznowienie rozmowy: bezpośrednie przywrócenie kontekstu i kontynuowanie niedokończonych zadań.
- Podgląd szczegółów: odczytanie pełnej treści sesji w trybie pełnoekranowym.
- Usunięcie sesji: bezpośrednie pozbycie się tej niepotrzebnej lub błędnej sesji.

## Utrzymuj porządek: sprzątanie sesji

Gdy zbyt wiele sesji historycznych zaczyna przeszkadzać w pracy, regularne sprzątanie staje się konieczne. `x claude sess rm` zapewnia bezpieczne i elastyczne usuwanie.

### 1. Bezpieczny podgląd (dry run)

Przed wykonaniem usunięcia zalecamy najpierw sprawdzić, co zostanie usunięte, aby uniknąć przypadkowego skasowania ważnych zapisów:

```bash
# Tylko wyświetl sesje, które zostaną usunięte, bez wykonywania operacji
x claude sess rm --dry-run <session_id>
```

![3](/pl/image/mod/claude.6_3.webp)

### 2. Usuwanie zbiorcze

Obsługuje usuwanie kilku wskazanych identyfikatorów sesji naraz, co pozwala szybko pozbyć się sesji śmieciowych:

```bash
x claude sess rm <session_id_1> <session_id_2> <session_id_3>
```

## Najczęściej zadawane pytania (FAQ)

### P1: Czy mogę zobaczyć całą historię Claude Code bez wchodzenia do konkretnych katalogów projektów?

Tak. Polecenie `x claude sess ls -a` wypisuje historyczne sesje ze wszystkich ścieżek projektów na tej maszynie. Podobnie w trybie interaktywnym FZF zwykle wczytywane są indeksy globalne (zależnie od konkretnej konfiguracji), co pozwala przeszukiwać kontekst w różnych projektach.

### P2: Jak obejrzeć pełną treść starej sesji bez jej usuwania?

Jeśli nie potrzebujesz interaktywnego wyszukiwania, a chcesz po prostu szybko wypisać treść sesji (na przykład żeby skopiować ją do dokumentu), możesz użyć polecenia `cat` lub `preview`:

- `x claude sess preview <session_id>`: wyświetla przebieg rozmowy w zwięzłym i czytelnym formacie (co pytał użytkownik, co odpowiedział asystent), co nadaje się do szybkiego przeglądu.
- `x claude sess cat <session_id>`: wypisuje dane rozmowy w formacie TSV/JSON, co nadaje się do dalszego przetwarzania (na przykład zliczania zużycia tokenów czy analizy wzorców promptów).
