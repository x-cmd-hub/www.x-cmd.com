---
url: /pl/start/dependency.md
---

# Zależności uruchomieniowe

`x-cmd` od początku projektu przyjmuje filozofię **minimalnych zależności**, dzięki czemu użytkownicy mogą go sprawnie zainstalować i uruchomić w różnych środowiskach systemowych bez konieczności instalowania dodatkowych, złożonych komponentów.

## Podstawowe zależności od narzędzi preinstalowanych w systemie

Działanie x-cmd zależy od podstawowych narzędzi dostarczanych z systemem (takich jak ls, cat, mkdir, find, curl, awk). Pozostałe narzędzia rozszerzające funkcje (takie jak `7za`, `yq`, `fzf`) x-cmd wyszukuje w bieżącym środowisku przy pierwszym użyciu. Jeśli nie zostaną znalezione, pobiera je z oficjalnego źródła pkg x-cmd (a w przypadku nielicznych korzystających ze schematu pixi — z oficjalnego źródła conda), bez konieczności ręcznej instalacji przez użytkownika.

::::ul
:::li `curl`/`wget`
Funkcje x-cmd związane z żądaniami sieciowymi opierają się głównie na `curl`. Jeśli curl nie jest dostępny w środowisku, x-cmd automatycznie użyje `wget`, aby pobrać curl.
:::
:::li `awk`
Funkcje x-cmd związane z przetwarzaniem tekstu mocno zależą od awk.
:::
::::

## O AWK

Wersje `awk` w różnych środowiskach mogą się różnić — np. wyrażeniami regularnymi, obsługą UTF-8, strategiami buforowania przy przetwarzaniu strumieni itd. Dołożyliśmy wszelkich starań, aby zoptymalizować zgodność. Jeśli napotkasz jakikolwiek problem, zgłoś [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip Aby ułatwić odtworzenie i zlokalizowanie problemu, podaj w issue **logi błędów/zrzuty ekranu**, **środowisko systemowe**, **wersję AWK** oraz inne istotne informacje.
:::

### Popularne implementacje AWK

| awk | System | Wersja |
| --- | --- | --- |
| mawk | seria debian/ubuntu | 1.3.3/1.3.4 |
| nawk | macos | wersja nawk preinstalowana w macos 11 (Big Sur, wydany w 2020) i nowszych systemach |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora i inne systemy | |

### MacOS i nawk

**Biblioteka awk w x-cmd jest zorganizowana według plików**, a awk dostarczany z MacOS 10 (Catalina) to starsza wersja nawk, która nie akceptuje wielu argumentów `-f <awk-filepath>`. Użycie x-cmd w tym środowisku skończy się błędem: `/usr/bin/awk: too many -f options`.

:::warning Dlaczego nie wspieramy zgodności ze starszymi wersjami nawk?
Projektując moduł awk w 2022 r. wypróbowano kilka alternatywnych rozwiązań (na przykład generowanie scalonych plików awk w czasie działania), ale ich wady były oczywiste:
1. W czasie działania powstają pliki tymczasowe, co oznacza dodatkowe obciążenie systemu plików i koszty zarządzania
2. Przy każdym uruchomieniu trzeba sprawdzić, czy pliki zależności się zaktualizowały, co wydłuża czas uruchamiania
3. Wiele wersji x-cmd u jednego użytkownika zwiększa koszty zarządzania wygenerowanymi plikami

Z uwagi na to, że wersji awk bez obsługi tej funkcji będzie coraz mniej, podjęto decyzję o rezygnacji z obsługi tej wersji nawk.
:::

**Rozwiązania**:

::::ol
:::li Opcja 1: zaktualizuj AWK
Użytkownicy mogą użyć polecenia `x cosmo use awk`, aby uzyskać binarny awk dostarczany przez cosmo. Po wczytaniu x-cmd w środowisku ten awk będzie preferowany; alternatywnie można zainstalować GAWK przez Homebrew (`brew install gawk`).
:::
:::li Opcja 2: zaktualizuj system MacOS
Zdecydowanie zalecamy aktualizację wersji macOS; z jednej strony nowe wersje MacOS (stan na 2024 r.) nadal wspierają procesory Intel, a z drugiej aktualizacja umożliwia terminowe otrzymywanie poprawek bezpieczeństwa.
:::
::::
