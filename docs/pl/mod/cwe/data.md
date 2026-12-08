---
url: /pl/mod/cwe/data.md
---
# x cwe data

Zarządzaj lokalną pamięcią podręczną CWE; sprawdź jej lokalizację, stan i bazowy adres URL

## Przykłady

Pokaż lokalizację pamięci podręcznej, lustro i wiek katalogu

```sh
x cwe data status
```

Ponownie pobierz katalog z MITRE

```sh
x cwe data update
```

Wypisz katalog główny pamięci podręcznej

```sh
x cwe data root
```

Wypisz nadrzędni bazowy URL, z którym komunikuje się pobieracz

```sh
x cwe data base
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | Pokaż katalog pamięci podręcznej, lustro i wiek katalogu (domyślna podkomenda) |
| [x cwe data update](#x-cwe-data-update) | Odśwież katalog z MITRE (wymusza ponowne pobranie) |
| [x cwe data root](#x-cwe-data-root) | Wypisz ścieżkę katalogu głównego pamięci podręcznej na dysku |
| [x cwe data csv](#x-cwe-data-csv) | Wypisz ścieżkę na dysku do pliku 2000.csv w pamięci podręcznej |
| [x cwe data zip](#x-cwe-data-zip) | Wypisz ścieżkę na dysku do pliku 2000.csv.zip w pamięci podręcznej |
| [x cwe data base](#x-cwe-data-base) | Wypisz nadrzędni bazowy URL (zależy od --tag) |
| [x cwe data ensure](#x-cwe-data-ensure) | Pobierz katalog, jeśli brakuje go lub jest nieaktualny (TTL 30 dni) |
| [x cwe data fetch](#x-cwe-data-fetch) | Pobierz pojedynczy URL do pliku (wyjście awaryjne) |


### x cwe data status

Pokaż katalog pamięci podręcznej, lustro i wiek katalogu (domyślna podkomenda)


- **Użycie**:

```sh
x cwe data status
```

### x cwe data update

Odśwież katalog z MITRE (wymusza ponowne pobranie)


- **Użycie**:

```sh
x cwe data update|refresh
```

### x cwe data root

Wypisz ścieżkę katalogu głównego pamięci podręcznej na dysku


- **Użycie**:

```sh
x cwe data root
```

### x cwe data csv

Wypisz ścieżkę na dysku do pliku 2000.csv w pamięci podręcznej


- **Użycie**:

```sh
x cwe data csv
```

### x cwe data zip

Wypisz ścieżkę na dysku do pliku 2000.csv.zip w pamięci podręcznej


- **Użycie**:

```sh
x cwe data zip
```

### x cwe data base

Wypisz nadrzędni bazowy URL (zależy od --tag)


- **Użycie**:

```sh
x cwe data base
```

### x cwe data ensure

Pobierz katalog, jeśli brakuje go lub jest nieaktualny (TTL 30 dni)


- **Użycie**:

```sh
x cwe data ensure
```

### x cwe data fetch

Pobierz pojedynczy URL do pliku (wyjście awaryjne)


- **Użycie**:

```sh
x cwe data fetch
```