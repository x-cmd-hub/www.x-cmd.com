---
url: /pl/start/system-installation.md
---

# Instalowanie x-cmd przez systemowego menedżera pakietów

x-cmd można zainstalować przez wbudowany w system menedżer pakietów.

:::warning
Metoda instalowania `x-cmd` przez systemowego menedżera pakietów jest wciąż eksperymentalna. Używaj jej z ostrożnością.
:::

## Charakterystyka instalacji przez systemowego menedżera pakietów

1. x-cmd jest zaprojektowany tak, aby działał bez uprawnień, więc domyślnie instaluje się wyłącznie w przestrzeni użytkownika bieżącego. Bieżąca wersja nie ma jeszcze współdzielenia danych między użytkownikami. W przypadku instancji `x-cmd` zainstalowanych przez systemowego menedżera pakietów każdy użytkownik musi aktywować i skonfigurować ją osobno.

2. Chociaż `x-cmd` można wywołać jako zewnętrzne polecenie, jego przewagą jest głęboka możliwość dostosowania i integracja z interaktywnym shellem. Wczytywanie `x-cmd` przy starcie shella maksymalizuje zalety modułów (szybsze uruchamianie, automatyczna modyfikacja zmiennych środowiskowych itd.).

## Proces instalacji i zasady

Instalowanie `x-cmd` przez menedżera pakietów sprowadza się do umieszczenia stabilnej wersji kodu źródłowego `x-cmd` w katalogu globalnie czytelnym (np. `/usr/share/x-cmd`) oraz skryptu wykonywalnego o nazwie `x-cmd` w `/usr/bin`.

Ponieważ instalacja przez systemowego menedżera pakietów nie nadaje się do modyfikowania katalogu HOME konkretnego użytkownika, po udanej instalacji użytkownik musi jawnie wywołać polecenie `x-cmd`, aby dokończyć aktywację. Ten krok skopiuje kod źródłowy z `/usr/share/x-cmd` do katalogu `$HOME/.x-cmd.root` użytkownika.

:::tip Dlaczego kopiowanie, a nie dowiązania symboliczne?
Aby uniknąć problemów z brakującym kodem lub niespójnością wersji w środowisku użytkownika, gdy systemowy menedżer pakietów w przyszłości zaktualizuje lub usunie `x-cmd`. Ta metoda zapewnia niezależność i stabilność środowiska każdego użytkownika.
:::

<!-- :::info O wersjach
Ze względu na cykle recenzji zgłoszeń wersja x-cmd w systemowych menedżerach pakietów może być starszą stabilną wersją (zwykle 5-10 wersji minorowych wstecz). Użytkownicy mogą po aktywacji zaktualizować do najnowszej wersji poleceniem `x upgrade`.
::: -->

:::

## Obecnie obsługiwane systemowi menedżerowie pakietów

::::ol
:::li Krok 1: wybierz instalację menedżerem pakietów właściwym dla systemu

| Menedżer pakietów | Polecenie instalacji |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` lub `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = Oczekiwanie na recenzję społeczności
:::

:::li Krok 2: aktywuj w środowisku bieżącego użytkownika po udanej instalacji
```bash
x-cmd
```

Polecenie aktywujące zainstaluje `x-cmd` w katalogu użytkownika (`$HOME/.x-cmd.root`) i skonfiguruje środowisko shella.

**Koniecznie wykonaj ten krok!**
:::

:::li Krok 3: (opcjonalnie) skonfiguruj shell nieposixowy

Krok 2 nie skonfiguruje automatycznie ładowania dla shellow nieposixowych. Użytkownik musi ustawić to jawnie:

| Shell nieposixowy | Polecenie konfiguracyjne |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

Jeśli shell już wczytał x-cmd, możesz używać bezpośrednio `x` zamiast `x-cmd`.
:::
::::

## Kierunki dalszego rozwoju

::::ul
:::li Współdzielony kod źródłowy x-cmd dla wielu użytkowników
Obecna strategia instalacji systemowej i aktywacji jest bardzo zachowawcza, a jej głównymi celami są stabilność i dostępność. Kod źródłowy x-cmd jest mały (po kompresji gzip tylko 1.5MB), więc potrzeba optymalizacji pamięci dyskowej nie jest duża.
:::

:::li Współdzielony [x-cmd pkg](/pl/pkg.md), aby unikać podwójnych pobrań (wysoki priorytet)
1. **Główna optymalizacja — sieć**: priorytetowo optymalizujemy mechanizm współdzielenia pamięci podręcznej pobierania między użytkownikami, aby unikać podwójnych pobrań pakietów instalacyjnych. Używamy ścisłej weryfikacji skrótów, aby zapobiec manipulowaniu pamięcią podręczną użytkownika lub jej podrobieniem.
2. **Dodatkowa optymalizacja — pamięć dyskowa**: rozważamy użycie dowiązań symbolicznych lub twardych, aby współdzielić instalacje oprogramowania między wieloma użytkownikami. Wymaga to pracy w trybie uprawnień albo wykorzystania określonych użytkowników i grup do zarządzania współdzieloną przestrzenią oprogramowania.
:::
::::

## Najczęściej zadawane pytania

:::details Dlaczego wspieramy instalację przez systemowego menedżera pakietów, skoro jest już skrypt instalacyjny? {open}

Systemowi menedżerowie pakietów lepiej pasują do przyzwyczajeń użytkowników dystrybucji, naturalnie wplatają się w przepływ zarządzania oprogramowaniem w systemie i ujednolicają instalację, aktualizację, odinstalowanie oraz zarządzanie wersjami. Sprawiają też, że lepiej nadają się do Dockera, CI/CD i środowisk enterprise. Ponadto zapewniają instalację na poziomie systemu: instalujesz raz dla wszystkich użytkowników systemu. Wsparcie dla systemowych menedżerów pakietów nie ma więc zastępować skryptu instalacyjnego, lecz pomóc x-cmd lepiej wtopić się w ekosystem każdej dystrybucji.

:::

:::details Polecenie `x` nie działa po instalacji? {open}
Upewnij się, że wykonałeś polecenie `x-cmd`, aby aktywować x-cmd w bieżącym użytkowniku.

Jeśli to nie pomaga, sprawdź, czy plik konfiguracyjny shella (np. `.bashrc`, `.zshrc` itd.) jest poprawnie skonfigurowany zmiennymi środowiskowymi i funkcjami shella x-cmd. Możesz spróbować zrestartować shell albo ręcznie wczytać plik konfiguracyjny shella.
:::

<!-- :::details Wersja x-cmd zainstalowana przez systemowego menedżera pakietów jest zbyt stara? {open}
Wersja `x-cmd` w systemowych menedżerach pakietów zwykle nieznacznie odbiega od najnowszej stabilnej. Po aktywacji `x-cmd` możesz zaktualizować do najnowszej wersji poleceniem `x upgrade`.

Pamiętaj, że zaktualizuje to tylko wersję `x-cmd` w katalogu bieżącego użytkownika; wersja w globalnym katalogu systemowym pozostanie stara.
::: -->

:::details Jak odinstalować `x-cmd` zainstalowany przez systemowego menedżera pakietów? {open}
Użyj polecenia odpowiedniego menedżera pakietów, aby odinstalować `x-cmd`. Na przykład w systemach z `apt` można użyć `sudo apt remove x-cmd`.

Po odinstalowaniu może być konieczne ręczne usunięcie katalogu `$HOME/.x-cmd.root` oraz uporządkowanie konfiguracji związanych z `x-cmd` w plikach konfiguracyjnych shella.
:::

:::details Dlaczego trzeba kopiować kod źródłowy `x-cmd` do katalogu użytkownika? {open}
Jak wspomniano wyżej, chodzi o to, aby aktualizacja lub usunięcie `x-cmd` przez systemowego menedżera pakietów nie wpływały na środowisko `x-cmd` użytkownika. Kopiowanie kodu źródłowego zapewnia niezależność i stabilność środowiska `x-cmd` każdego użytkownika.
:::

:::details Czym różni się instalacja przez systemowego menedżera pakietów od instalacji ręcznej? {open}
Główne różnice dotyczą miejsca instalacji i zarządzania wersjami:
- Instalacja przez systemowego menedżera pakietów umieszcza `x-cmd` w globalnym katalogu systemowym, a wersjami zarządza systemowy menedżer pakietów
- Instalacja ręczna umieszcza `x-cmd` w katalogu użytkownika, a wersjami zarządza użytkownik
- Instalacja przez systemowego menedżera pakietów wymaga ręcznej aktywacji przez użytkownika, podczas gdy instalacja ręczna zwykle aktywuje się automatycznie
:::

:::
