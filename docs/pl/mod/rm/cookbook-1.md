---
url: /pl/mod/rm/cookbook-1.md
---

# x rm - bezpieczniejsze i bardziej elastyczne usuwanie plików

Polecenie `rm` to podstawowe narzędzie w systemach Linux/Unix do usuwania plików i katalogów. Jednak po jego wykonaniu odzyskanie danych za pomocą natywnego `rm` jest zwykle bardzo trudne, dlatego trzeba operować z dodatkową ostrożnością. Moduł `rm` z x-cmd rozbudowuje natywne polecenie `rm`, dając bezpieczniejsze i bardziej elastyczne możliwości usuwania plików, szczególnie przydatne w scenariuszach z podwyższonymi wymaganiami co do bezpieczeństwa danych.

## Kluczowe możliwości

::::ul
:::li Filtrowanie pustych plików (`x rm -e`)
Opcja `x rm -e` lub `x rm --empty` pozwala usuwać wyłącznie puste pliki (pliki o rozmiarze 0 bajtów). Jest to bardzo przydatne w scenariuszach takich jak sprzątanie plików tymczasowych i logów, bo pozwala uniknąć przypadkowego usunięcia ważnych danych. Można ją łączyć z innymi opcjami `rm`, na przykład `x rm -e -r /tmp/logs` rekurencyjnie usunie wszystkie puste pliki i puste katalogi w `/tmp/logs`.
:::

:::li Tryb potoku (`x rm -` lub `x rm --pipe`)
`x rm -` lub `x rm --pipe` włącza tryb potoku, który pozwala czytać listę plików ze standardowego wejścia (stdin) i je usuwać. Dzięki temu `x rm` można łączyć z innymi poleceniami w bardziej złożonych operacjach hurtowego usuwania. Na przykład `find . -name "*.bak" | x rm -` usunie wszystkie pliki kończące się na `.bak` w bieżącym katalogu. W trybie potoku `x rm` dzieli wejście na linie, traktując każdą linię jako ścieżkę pliku.
:::

:::li Pełna zgodność z natywnym poleceniem `rm`
`x rm` jest w pełni zgodne ze wszystkimi poleceniami i opcjami natywnego `rm`, więc możesz używać `x rm` dokładnie tak jak natywnego `rm`. Na przykład `x rm -r /path/to/directory` działa tak samo jak `rm -r /path/to/directory`.
:::
::::

## Szczegółowe przykłady użycia

1.  **Usunięcie pojedynczego pliku**:

    ```bash
    x rm file.txt
    ```

    To usunie plik o nazwie `file.txt`.

2.  **Usunięcie wielu plików**:

    ```bash
    x rm file1.txt file2.txt file3.txt
    ```

    To usunie trzy pliki: `file1.txt`, `file2.txt` i `file3.txt`.

3.  **Rekurencyjne usunięcie katalogu wraz z zawartością**:

    ```bash
    x rm -r directory
    ```

    To usunie katalog o nazwie `directory` wraz ze wszystkimi podkatalogami i plikami.

4.  **Wymuszone usunięcie pliku bez pytania o potwierdzenie**:

    ```bash
    x rm -f file.txt
    ```

    To wymusi usunięcie `file.txt`, nawet jeśli plik jest tylko do odczytu, bez żadnych pytań.

5.  **Usunięcie wyłącznie pustych plików**:

    ```bash
    x rm -e file1.txt file2.txt
    ```

    To usunie `file1.txt` i `file2.txt`, jeśli są puste; jeśli pliki nie są puste, nie zostaną usunięte.
    Jeśli file1.txt nie istnieje, pojawi się ostrzeżenie: `rm:warn "File not found -> file1.txt`

6.  **Odczytanie listy plików ze standardowego wejścia i usunięcie**:

    ```bash
    echo "file1.txt\nfile2.txt" | x rm -
    ```

    To usunie dwa pliki: `file1.txt` i `file2.txt`.

7.  **Połączenie z poleceniem `find`, aby usunąć wybrane pliki**:

    ```bash
    find . -name "*.log" -print0 | x args -0 x rm -f --
    ```
    Albo prościej
    ```bash
    find . -name "*.log" | x rm --pipe
    ```

    To usunie wszystkie pliki kończące się na `.log` w bieżącym katalogu.

8.  **Usunięcie dużej liczby plików (zoptymalizowane)**
    ```bash
    find . -name "*.log" | x rm -
    ```
    Przy usuwaniu dużej liczby plików tryb potoku pozwala uniknąć problemu zbyt długiej listy argumentów wiersza poleceń. `x rm` jest wewnętrznie zoptymalizowane tak, aby przetwarzać listy plików wsadowo.

## Najczęściej zadawane pytania

::::ul
:::li Czym różni się `x rm` od natywnego `rm`?
`x rm` to rozbudowana wersja `rm`, która przede wszystkim dodaje obsługę filtrowania pustych plików i trybu potoku, pozostając w pełni zgodna ze wszystkimi możliwościami natywnego `rm`.
:::

:::li Czy `x rm` obsługuje kosz?
Sam `x rm` nie udostępnia funkcji kosza. Jeśli potrzebujesz kosza, rozważ użycie innych narzędzi, takich jak `trash-cli`.
:::

:::li Jak uniknąć przypadkowego usunięcia plików?
- Użyj `x rm -e`, aby usuwać wyłącznie puste pliki.
- Uważnie sprawdzaj listę plików przed wykonaniem operacji usuwania.
- Regularnie twórz kopie zapasowe ważnych danych.
:::
::::

## Podsumowanie

Moduł `rm` z x-cmd podnosi bezpieczeństwo i elastyczność polecenia `rm`, udostępniając takie funkcje jak filtrowanie pustych plików i tryb potoku. Niezależnie od tego, czy chodzi o codzienne zarządzanie plikami, czy pisanie złożonych skryptów, `x rm` może być twoim bardziej niezawodnym i wydajnym narzędziem. Mamy nadzieję, że ten przewodnik pomoże ci szybko zacząć używać `x rm` i bezpiecznie efektywnie zarządzać plikami!
