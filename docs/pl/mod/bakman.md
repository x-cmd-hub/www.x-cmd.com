---
url: /pl/mod/bakman.md
---
# x bakman

Proste narzędzie do tworzenia kopii zapasowych i przywracania plików.



Funkcje:
- Automatycznie tworzy kopie zapasowe ze znacznikiem czasu
- Obsługuje wypisywanie, przywracanie i czyszczenie kopii zapasowych
- Kopie zapasowe są przechowywane z oryginalną strukturą ścieżek


::: tip Lokalizacja kopii zapasowych: $___X_CMD_ROOT_DATA/bakman/
Format znacznika czasu: YYMMDD_HHMMSS
:::


## Przykłady

Przykład: wykonaj kopię zapasową pojedynczego pliku

```sh
x bakman backup /path/to/config.json
```

Przykład: wykonaj zbiorczą kopię zapasową wielu plików konfiguracyjnych

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Przykład: wypisz wszystkie kopie zapasowe

```sh
x bakman list
```

Przykład: wypisz wszystkie wersje kopii zapasowej pliku

```sh
x bakman list /path/to/config.json
```

Przykład: przywróć do najnowszej wersji

```sh
x bakman restore /path/to/config.json
```

Przykład: przywróć do określonej wersji

```sh
x bakman restore /path/to/config.json 260319_075050
```

Przykład: pokaż pełną ścieżkę najnowszej kopii zapasowej

```sh
x bakman latest /path/to/config.json
```

Przykład: wyczyść stare kopie zapasowe, zachowaj 5 najnowszych (domyślnie)

```sh
x bakman clean /path/to/config.json
```

Przykład: własna liczba, zachowaj 10 najnowszych

```sh
x bakman clean /path/to/config.json 10
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bakman backup](/pl/mod/bakman/backup.md) | Utwórz kopię zapasową pliku(ów) ze znacznikiem czasu |
| [x bakman restore](/pl/mod/bakman/restore.md) | Przywróć plik z kopii zapasowej |
| [x bakman list](/pl/mod/bakman/list.md) | Wypisz pliki kopii zapasowej |
| [x bakman clean](/pl/mod/bakman/clean.md) | Wyczyść stare kopie zapasowe, zachowując N najnowszych |
| [x bakman latest](/pl/mod/bakman/latest.md) | Pokaż ścieżkę najnowszej kopii zapasowej pliku |
