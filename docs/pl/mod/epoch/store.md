---
url: /pl/mod/epoch/store.md
---
# x epoch store

Operacje na plikach epoch oparte na magazynie (write, read, is, rm); obsługuje nadpisanie ścieżek przez --store/--fp


::: info
Rozwiązywanie ścieżki: --fp &lt;path&gt; nadpisuje wszystko; w przeciwnym razie &lt;--store&gt;/&lt;key&gt; z domyślnym --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
Szybka kontrola świeżości pliku w magazynie? Wystarczy `x epoch store --le 5m <key>` — bez podpolecenia domyślnie używane jest is
:::

::: tip
Zapisano wiersze metadanych (np. key=v version=2)? `read` bierze tylko wiersz 1 (epoch); resztę pobierz przez `cat` / `tail -n +2` / `awk`
:::

::: tip
Potrzebujesz precyzji milisekundowej? Dodaj --real do write; plik stanie się 1710000000.123; is rozpozna część dziesiętną i użyje milisekund
:::


## Przykłady

Przykład: oznacz artefakty kompilacji bieżącą epoką

```sh
x epoch store write build-artifacts
```

Przykład: artefakty kompilacji są świeże, jeśli oznaczono je w ciągu ostatniej godziny

```sh
x epoch store is --le 1h build-artifacts
```

Przykład: odczytać znacznik czasu kompilacji (porównywalny w skryptach)

```sh
x epoch store read build-artifacts
```

Przykład: usuń znacznik kompilacji (brak błędu, jeśli go nie ma)

```sh
x epoch store rm build-artifacts
```

Scenariusz: oznacz metadane pakietu + sprawdzenie 7-dniowego TTL (pełny przepływ)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Scenariusz: po zapisie przejrzeć cały plik (w tym wiersze metadanych)

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

Scenariusz: znacznik czasu w pamięci podręcznej użytkownika + sprawdzenie 1-dniowego TTL

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | Zapisz bieżącą epokę do &lt;store&gt;/&lt;key&gt; (wiersz 1 = epoch, kolejne wiersze = metadane) |
| [x epoch store read](#x-epoch-store-read) | Odczytaj i wypisz &lt;store&gt;/&lt;key&gt; (tylko wiersz 1, epoch) |
| [x epoch store is](#x-epoch-store-is) | Sprawdzić, czy &lt;store&gt;/&lt;key&gt; mieści się w określonym czasie od teraz (wymagane --le i/lub --ge) |
| [x epoch store exist](#x-epoch-store-exist) | Sprawdzić, czy &lt;store&gt;/&lt;key&gt; istnieje (przez rozwiązywanie magazynu; kod wyjścia 0/1, bez wyniku) |
| [x epoch store rm](#x-epoch-store-rm) | Usuń &lt;store&gt;/&lt;key&gt; (brak błędu, jeśli pliku nie ma) |
| [x epoch store which](#x-epoch-store-which) | Wypisz rozwiązaną ścieżkę &lt;store&gt;/&lt;key&gt; (bez operacji na plikach, tylko rozwiązywanie ścieżki) |


### x epoch store write

Zapisz bieżącą epokę do &lt;store&gt;/&lt;key&gt; (wiersz 1 = epoch, kolejne wiersze = metadane)


- **Przykłady**:

Przykład: oznacz artefakty kompilacji bieżącą epoką

```sh
x epoch store write build-artifacts
```

Przykład: zapisz w formacie real (is automatycznie wykryje precyzję milisekundową)

```sh
x epoch store write --real build-artifacts
```

Przykład: zapisz epoch, a następnie dopisz wiersze metadanych; użyj --fp dla katalogu pamięci podręcznej użytkownika

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Użycie**:

```sh
x epoch store write [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--real` | Zapisz sekundy z częścią dziesiętną (np. 1710000000.123); is automatycznie użyje precyzji milisekundowej |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu (domyślnie $___X_CMD_ROOT_DATA/epoch/store) |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku (nadpisuje --store + &lt;key&gt;) |


### x epoch store read

Odczytaj i wypisz &lt;store&gt;/&lt;key&gt; (tylko wiersz 1, epoch)


- **Przykłady**:

Przykład: odczytać znacznik czasu artefaktów kompilacji

```sh
x epoch store read build-artifacts
```

Przykład: użyj --fp dla jawnej ścieżki w katalogu pamięci podręcznej użytkownika

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Użycie**:

```sh
x epoch store read [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku |


### x epoch store is

Sprawdzić, czy &lt;store&gt;/&lt;key&gt; mieści się w określonym czasie od teraz (wymagane --le i/lub --ge)


- **Przykłady**:

Przykład: artefakty kompilacji są świeże, jeśli oznaczono je w ciągu ostatniej godziny

```sh
x epoch store is --le 1h build-artifacts
```

Przykład: metadane pakietu mają od 1 do 5 minut

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

Przykład: użyj --fp, aby sprawdzić 1-dniowe TTL w pamięci podręcznej użytkownika

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

Przykład: pamięć podręczna istnieje, ale ma ponad 1 godz. — wymaga odtworzenia

```sh
x epoch store is --ge 1h build-artifacts
```

- **Użycie**:

```sh
x epoch store is [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | Górna granica: musi mieścić się w tym czasie od teraz (wymagane, jeśli nie podano --ge); --in to synonim |
| `--ge` &lt;duration&gt; | Dolna granica: musi mieć co najmniej ten wiek (np. 1h = co najmniej 1 godzina temu) |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku (nadpisuje --store + &lt;key&gt;) |


### x epoch store exist

Sprawdzić, czy &lt;store&gt;/&lt;key&gt; istnieje (przez rozwiązywanie magazynu; kod wyjścia 0/1, bez wyniku)


- **Przykłady**:

Przykład: kontynuuj tylko wtedy, gdy plik pamięci podręcznej istnieje

```sh
x epoch store exist build-artifacts
```

Przykład: pamięć podręczna istnieje i ma ponad 1 godz. — wymaga odtworzenia

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Użycie**:

```sh
x epoch store exist [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku |


### x epoch store rm

Usuń &lt;store&gt;/&lt;key&gt; (brak błędu, jeśli pliku nie ma)


- **Przykłady**:

Przykład: usuń znacznik kompilacji (brak błędu, jeśli go nie ma)

```sh
x epoch store rm build-artifacts
```

Przykład: użyj --fp, aby usunąć jawną ścieżkę w katalogu pamięci podręcznej użytkownika

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Użycie**:

```sh
x epoch store rm [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku |


### x epoch store which

Wypisz rozwiązaną ścieżkę &lt;store&gt;/&lt;key&gt; (bez operacji na plikach, tylko rozwiązywanie ścieżki)


- **Przykłady**:

Przykład: wypisz pełną ścieżkę &lt;store&gt;/build-artifacts

```sh
x epoch store which build-artifacts
```

Przykład: użyj --store, aby zobaczyć rozwiązaną ścieżkę we własnym katalogu

```sh
x epoch store which --store /tmp/alt build-artifacts
```

Przykład: --fp po prostu wypisuje jawną ścieżkę w katalogu pamięci podręcznej użytkownika

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Użycie**:

```sh
x epoch store which [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--store` &lt;dir&gt; | Nadpisz katalog magazynu |
| `--fp` &lt;path&gt; | Użyj jawnej pełnej ścieżki pliku |
