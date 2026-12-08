---
url: /pl/mod/cd/cookbook-4.md
---

# x cd (4) - Aliasy katalogów

## Ustawianie aliasu katalogu

`c -r <...>` to skrót od polecenia `x cd --relm <...>`.

Użyj poniższego polecenia, aby ustawić alias katalogu `xcbin` tak, aby wskazywał na katalog `~/.x-cmd.root/bin`.

```sh
c -r set xcbin ~/.x-cmd.root/bin
```

## Używanie aliasu katalogu

Zwykle ścieżka zaczynająca się od dwukropka `:` oznacza użycie aliasu katalogu.

Na przykład użycie **aliasu katalogu `xcbin`** ustawionego w demo 1, aby przejść do katalogu `~/.x-cmd.root/bin`.

```sh
c :xcbin
```

## Wypisywanie istniejących aliasów katalogów

W scenariuszu interaktywnym **x-cmd** udostępnia interaktywną aplikację, która pozwala szybko wyszukiwać i oglądać istniejące aliasy katalogów.

```sh
c -r ls
```

Po wybraniu pozycji w interaktywnej aplikacji i naciśnięciu Enter pojawi się dodatkowe menu operacji, na przykład przejście do odpowiedniego folderu, usunięcie aliasu katalogu i tym podobne.

## Usuwanie aliasu katalogu

Usuń alias katalogu `xcbin` ustawiony w demo 1.

```sh
c -r rm xcbin
```
