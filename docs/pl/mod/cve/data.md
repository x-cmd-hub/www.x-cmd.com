---
url: /pl/mod/cve/data.md
---
# x cve data

Zarządzaj lokalną pamięcią podręczną CVE; sprawdzaj jej lokalizację, stan i bazowy URL

## Przykłady

Pokaż lokalizację pamięci podręcznej, mirror i wiek plików dla każdego roku

```sh
x cve data status
```

Odśwież równolegle manifest i wszystkie pliki roczne

```sh
x cve data update
```

Wypisz katalog główny pamięci podręcznej

```sh
x cve data root
```

Wypisz bazowy URL nadrzędny, z którym komunikuje się fetcher

```sh
x cve data base
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Pokaż katalog pamięci podręcznej, mirror i wiek plików dla każdego roku (domyślna podkomenda) |
| [x cve data update](#x-cve-data-update) | Odśwież manifest i wszystkie pliki roczne (HTTP/2 równolegle) |
| [x cve data root](#x-cve-data-root) | Wypisz ścieżkę główną pamięci podręcznej na dysku |
| [x cve data index](#x-cve-data-index) | Wypisz ścieżkę na dysku do index.tsv |
| [x cve data year](#x-cve-data-year) | Wypisz ścieżkę na dysku do cve-YYYY.tsv dla podanego roku |
| [x cve data base](#x-cve-data-base) | Wypisz bazowy URL nadrzędny (zależy od --tag / --ghproxy) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | Pobierz index.tsv, jeśli brakuje lub jest nieaktualny (TTL 1 dnia) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | Pobierz cve-YYYY.tsv, jeśli brakuje lub jest nieaktualny (1 dzień dla bieżącego roku, 30 dni dla starszych lat) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Pobierz hurtowo kilka lat jednym wywołaniem curl (multipleksowanie HTTP/2) |
| [x cve data fetch](#x-cve-data-fetch) | Pobierz pojedynczy URL do pliku (awansowane interfejs) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Pobierz wiele URL równolegle (awansowany interfejs) |


### x cve data status

Pokaż katalog pamięci podręcznej, mirror i wiek plików dla każdego roku (domyślna podkomenda)


- **Użycie**:

```sh
x cve data status
```

### x cve data update

Odśwież manifest i wszystkie pliki roczne (HTTP/2 równolegle)


- **Użycie**:

```sh
x cve data update|refresh
```

### x cve data root

Wypisz ścieżkę główną pamięci podręcznej na dysku


- **Użycie**:

```sh
x cve data root
```

### x cve data index

Wypisz ścieżkę na dysku do index.tsv


- **Użycie**:

```sh
x cve data index
```

### x cve data year

Wypisz ścieżkę na dysku do cve-YYYY.tsv dla podanego roku


- **Użycie**:

```sh
x cve data year <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | 4-cyfrowy rok, np. 2024 |


### x cve data base

Wypisz bazowy URL nadrzędny (zależy od --tag / --ghproxy)


- **Użycie**:

```sh
x cve data base
```

### x cve data ensure-index

Pobierz index.tsv, jeśli brakuje lub jest nieaktualny (TTL 1 dnia)


- **Użycie**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

Pobierz cve-YYYY.tsv, jeśli brakuje lub jest nieaktualny (1 dzień dla bieżącego roku, 30 dni dla starszych lat)


- **Użycie**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Pobierz hurtowo kilka lat jednym wywołaniem curl (multipleksowanie HTTP/2)


- **Użycie**:

```sh
x cve data ensure-years
```

### x cve data fetch

Pobierz pojedynczy URL do pliku (awansowane interfejs)


- **Użycie**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Pobierz wiele URL równolegle (awansowany interfejs)


- **Użycie**:

```sh
x cve data fetch-parallel
```