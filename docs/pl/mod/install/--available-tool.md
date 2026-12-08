---
url: /pl/mod/install/--available-tool.md
---
# x install --available-tool

Sprawdź dostępnych menedżerów pakietów w bieżącym środowisku

## Przykłady

Wypisz wszystkich obsługiwanych menedżerów pakietów (także niezainstalowanych)

```sh
x install --available-tool
```

Wypisz tylko zainstalowanych menedżerów pakietów

```sh
x install --available-tool --installed
```

## Użycie

```sh
x install --available-tool [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--installed` | Pokaż tylko zainstalowanych menedżerów pakietów |
| `--printname` | Wypisz tylko nazwy narzędzi |
| `--tsv` | Wyjście w formacie TSV |
| `--csv` | Wyjście w formacie CSV |
| `--app` | Wyświetl w trybie interaktywnej aplikacji |
