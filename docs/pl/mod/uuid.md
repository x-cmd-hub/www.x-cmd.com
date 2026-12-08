---
url: /pl/mod/uuid.md
---
# x uuid

Generuje UUID (uniwersalne identyfikatory), w tym formaty UUIDv4 i UUIDv7. UUIDv7 jest uporządkowany czasowo (RFC 9562, 2024), co zapewnia naturalne sortowanie i lepszą lokalizację indeksów bazy danych niż UUIDv4.


::: tip
Ten moduł został wydzielony z `x rand uuid` (od wersji v0.8.13); `x rand uuid` teraz przekierowuje do `x uuid`
:::

::: tip
Używaj v4 (`x uuid get`) dla silniejszej losowości i ukrycia znacznika czasu; używaj v7 w uporządkowanych scenariuszach, takich jak logowanie i sortowanie
:::


## Przykłady

Przykład: Wygeneruj UUID

```sh
x uuid
```

Przykład: Wygeneruj UUID (najpierw używa polecenia systemowego, w razie potrzeby pv4)

```sh
x uuid get
```

Przykład: Wygeneruj UUIDv7 (używa losowości systemowego UUID z bieżącym znacznikiem czasu v7)

```sh
x uuid v7
```

Przykład: Wygeneruj UUIDv4 (najpierw polecenie systemowe, w razie potrzeby urandom)

```sh
x uuid v4
```

Przykład: Wyodrębnij znacznik czasu w milisekundach z UUIDv7

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x uuid get](/pl/mod/uuid/get.md) | Wygeneruj UUID (najpierw używa polecenia systemowego uuid/uuidgen, w razie potrzeby pv4) |
| [x uuid v4](/pl/mod/uuid/v4.md) | Wygeneruj UUIDv4 (najpierw polecenie systemowe, w razie potrzeby czyste generowanie przez urandom) |
| [x uuid pv4](/pl/mod/uuid/pv4.md) | Czyste generowanie UUIDv4 (używa /dev/urandom, bez zależności od systemowego uuid/uuidgen) |
| [x uuid v7](/pl/mod/uuid/v7.md) | Wygeneruj UUIDv7 (format uporządkowany czasowo zgodny z RFC 9562).

Preferuje losowość systemowego UUID (/proc/sys/kernel/random/uuid lub uuid/uuidgen) z bieżącym znacznikiem czasu v7;

gdy brak systemowego źródła UUID, stosuje czyste generowanie UUIDv7 (pv7). |
| [x uuid pv7](/pl/mod/uuid/pv7.md) | Czyste generowanie UUIDv7 (używa /dev/urandom, bez zależności od systemowego uuid/uuidgen) |
| [x uuid parsev7](/pl/mod/uuid/parsev7.md) | Wyodrębnij zakodowany znacznik czasu Unix w milisekundach z ciągu UUIDv7 |
