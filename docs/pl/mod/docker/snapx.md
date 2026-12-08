---
url: /pl/mod/docker/snapx.md
---
# x docker snapx

Wejdź interaktywnie do wskazanego kontenera i wykonaj polecenie.

## Przykłady

Uruchom interaktywną powłokę w kontenerze o nazwie xal-jq.

```sh
x docker snapx --name xal-jq
```

## Użycie

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Polecenie do wykonania wewnątrz kontenera (np. sh, bash). |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Określ nazwę kontenera, do którego należy wejść. |
| `--env`, `-e` |  | Ustaw zmienne środowiskowe przekazywane do kontenera w formacie KEY=VALUE. |
| `--ws` |  | Określ ścieżkę przestrzeni roboczej montowaną do kontenera z hosta. |
| `--user` |  | Ustaw użytkownika, jako który polecenie zostanie wykonane wewnątrz kontenera (np. root, nobody). |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--pwd` | Ustaw katalog roboczy wewnątrz kontenera. Domyślnie dziedziczy bieżącą ścieżkę. |
| `--root`, `-r` | Uruchom polecenie w kontenerze jako root. Równoważne z `--user root`. |
