---
url: /pl/mod/htop/cookbook-1.md
---

# x htop - Narzędzie do monitorowania systemu w czasie rzeczywistym

## Szybka instalacja i użycie htop

htop to potężne interaktywne narzędzie do monitorowania systemu, które potrafi wyświetlać procesy, obciążenie procesora, pamięci, dysku i sieci w czasie rzeczywistym. Moduł `x htop` upraszcza instalację i użycie htop, dzięki czemu pozwala uruchomić go szybko nawet w środowiskach bez zainstalowanego htop. Korzysta z `pixi` (szybkiego menedżera pakietów, szczegóły znajdziesz na stronie [https://prefix.dev/](https://prefix.dev/) albo uruchom `x pixi --help`), aby automatycznie dokończyć instalację w tle.

### Szybki start

```bash
x htop
```

To uruchamia interaktywny widok procesów, który rozróżnia je kolorem i daje ci przejrzysty obraz zużycia zasobów systemu.

Polecenie automatycznie instaluje (jeśli trzeba) i uruchamia htop, wyświetlając informacje o zasobach systemu w czasie rzeczywistym. Możesz korzystać z wbudowanych poleceń htop do nawigacji i obsługi, na przykład sortowania procesów czy oglądania szczegółów procesu.

<!-- ![x htop](/pl/image/mod/htop.1.webp) *(Zrzut ekranu powinien zostać zastąpiony rzeczywistym obrazem)* -->

### Przekazywanie parametrów bezpośrednio do oryginalnego polecenia

`x htop` pozwala przekazywać parametry bezpośrednio do polecenia htop. Na przykład, aby zobaczyć pomoc htop:

```bash
x htop -- -h        # To jest tożsame co bezpośrednie uruchomienie polecenia `htop -h`.
x htop -- -u user   # Pokaż tylko procesy wskazanego użytkownika
```

## Funkcje

*   **Interaktywny interfejs**: obsługuje operacje myszką i klawiaturą
*   **Kolorowe wyświetlanie**: intuicyjnie pokazuje wykorzystanie procesora i pamięci
*   **Drzewo procesów**: pokazuje relacje między procesami
*   **Aktualizacje w czasie rzeczywistym**: dynamicznie odświeża dane

::: tip
W interfejsie htop:
- Naciśnij `P`, aby sortować według procesora
- Naciśnij `M`, aby sortować według pamięci
- Naciśnij `T`, aby sortować według czasu działania
- Naciśnij `F5`, aby przełączać widok drzewa procesów
:::

## Podsumowanie

Moduł `x htop` daje prosty i wygodny sposób korzystania z htop do monitorowania zasobów systemu. Dzięki obsłudze pixi eliminuje żmudne kroki ręcznej instalacji htop i pozwala od razu używać poleceń htop wraz z ich parametrami. Dzięki temu `x htop` to wydajne i łatwe w użyciu narzędzie do monitorowania systemu.
