---
url: /pl/mod/tailer/test.md
---
# x tailer test

Testuj przepustowość i opóźnienie tailera

## Przykłady

Przykład: domyślny test z 10000 komunikatów

```sh
x tailer test
```

Przykład: testuj 50000 komunikatów

```sh
x tailer test --count 50000
```

Przykład: ustaw próg GC na 20000 komunikatów

```sh
x tailer test --gc 20000
```

Przykład: ustaw rozmiar zapisu wsadowego na 500 komunikatów

```sh
x tailer test --batch-size 500
```

Przykład: użyj /tmp/tailer_test jako katalogu testów

```sh
x tailer test --dir /tmp/tailer_test
```

Przykład: uruchom nadawcę w kontenerze Docker

```sh
x tailer test --docker
```

Przykład: testuj obrazem bash:3

```sh
x tailer test --docker --docker-image bash:3
```

Przykład: testuj obrazem bash:3 i powłoką bash

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Użycie

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--count` |  | Liczba wiadomości do wysłania, domyślnie 10000 |
| `--dir` |  | Ścieżka do katalogu testów, domyślnie ./.tmp |
| `--batch-size` |  | Rozmiar partii przy zapisie do pliku opóźnień, domyślnie 1000 |
| `--gc` |  | Próg GC kolejki, plik kolejki jest rotowany po przetworzeniu tylu komunikatów, domyślnie 10000 |
| `--docker-image` |  | Nazwa obrazu Docker, domyślnie ubuntu |
| `--docker-shell` |  | Powłoka dla kontenera Docker, domyślnie bash |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--docker` | Uruchom nadawcę w kontenerze Docker |
