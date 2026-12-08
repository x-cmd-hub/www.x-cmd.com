---
url: /pl/start/uninstall.md
---

# Odinstalowywanie x-cmd

Ponieważ x-cmd jest wciąż na wczesnym etapie rozwoju, niektóre funkcje mogą być niedokończone. Przepraszamy za wszelkie niedogodności. Aby ułatwić użytkownikom przywrócenie środowiska systemowego, metodę odinstalowania umieszczamy w widocznym miejscu.

## Zasady odinstalowania

x-cmd ma być ekologiczne i przenośne, więc proces odinstalowania jest bardzo prosty. Zmiany, jakie x-cmd wprowadza w plikach katalogu użytkownika, ograniczają się do dwóch aspektów:

1. x-cmd pobiera cały kod i pliki uruchomieniowe do katalogu `$HOME/.x-cmd.root`
2. Aby automatycznie wczytywać x-cmd przy starcie basha i zsh, do plików `.bashrc` i `.zshrc` dodawany jest kod ładujący: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Metody odinstalowania

::::ol
:::li Odinstalowanie ręczne

Na podstawie powyższych zasad kroki odinstalowania wyglądają następująco:

1. **Usuń kod ładowania:** w plikach `.bashrc` i `.zshrc` (lub w pliku startowym odpowiedniego shella) znajdź linie zawierające `.x-cmd` i usuń je
2. **(Opcjonalnie) Usuń katalog x-cmd:** jeśli chcesz całkowicie usunąć kod, dane i pakiety x-cmd, skasuj katalog `$HOME/.x-cmd.root`
:::
:::li Odinstalowanie poleceniem

1. **Wyczyść automatyczne ładowanie:** wykonaj polecenie `x boot clear`, aby usunąć kod ładujący x-cmd z pliku konfiguracyjnego uruchamiania
2. **(Opcjonalnie) Usuń katalog x-cmd:** ręcznie skasuj katalog `$HOME/.x-cmd.root`: `rm -rf ~/.x-cmd.root`
:::
::::

## Uwagi

:::warning Usunięcie `$HOME/.x-cmd.root` może wywołać awarie działających instancji x-cmd
Usunięcie tego katalogu może spowodować awarie działających instancji x-cmd, ponieważ korzystają one z kodu, konfiguracji lub plików tymczasowych znajdujących się w tym katalogu.

Zalecenia:
1. **Zamknij wszystkie procesy shella związane z x-cmd przed usunięciem**
2. **Najpierw usuń kod ładowania:** jeśli nie chcesz od razu kasować katalogu `$HOME/.x-cmd.root` (np. z powodu zajętego miejsca na dysku), zalecamy usunięcie wyłącznie kodu ładowania. Usuń katalog dopiero po potwierdzeniu, że wszystkie powiązane procesy shella zostały zamknięte (np. po restarcie systemu)

Katalog `$HOME/.x-cmd.root` zwykle zawiera tylko rozpakowany kod i pliki konfiguracyjne, więc zajmuje niewiele miejsca; zawiera jednak także pliki binarne i pamięci podręczne, które mogą zajmować więcej miejsca na dysku.
:::

## Najczęściej zadawane pytania

:::details Dlaczego nie udostępniamy mechanizmu wykrywania procesów x-cmd? {open}
Obecnie każdy mechanizm wykrywania, czy x-cmd działa w innych shellowach, przynosi pewne nieakceptowalne skutki uboczne:

1. **Wymaga procesu w tle pozostającego w pamięci**
2. **Wymaga zapisywania plików, co może skutkować pozostałościami na dysku** — jeśli shell zakończy się nieprawidłowo, funkcja czyszcząca może się nie wykonać, zostawiając pliki szczątkowe
3. **Wydłuża czas uruchamiania**

Rozwiązanie z procesem w tle może zostać rozważone po v6.0.0 — wtedy podamy szczegółowe wyjaśnienie.
:::
