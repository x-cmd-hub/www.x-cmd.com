---
url: /pl/mod/docker/run.md
---
# x docker run

Utwórz i uruchom nowy kontener z obrazu

## Użycie

```sh
x docker run [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | obraz |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--dind` | Do kontenera zamontowano `/var/run/docker.sock`, co daje mu kontrolę nad demonem Dockera. |
| `--pwd` | Bieżący katalog został zamontowany do katalogu `/p` kontenera. |
| `--home` | Katalog domowy został zamontowany do katalogu `/h` kontenera. |
| `-x` | Zainstaluj x-cmd w nowym kontenerze |
