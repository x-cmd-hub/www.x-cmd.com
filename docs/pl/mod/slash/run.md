---
url: /pl/mod/slash/run.md
---
# x slash run

Uruchom wskazany slash command przez x agent request

## Przykłady

Przykład: uruchom review z opisem

```sh
x slash run review "Check the changes in this PR"
```

Przykład: uruchom bezpośrednio ze zdaniem opisowym

```sh
/review "Check the changes in this PR"
```

Przykład: pokaż metadane review

```sh
/review --info
```

Przykład: pokaż pełną zawartość review

```sh
/review --cat
```

## Użycie

```sh
x slash run [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa slash command |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--info` | Pokaż metadane slash command bez jego uruchamiania |
| `--cat` | Pokaż pełną zawartość slash command bez jego uruchamiania |
| `--debug` | Włącz tryb debugowania i na bieżąco wypisuj parsowanie JSON oraz dzienniki zdarzeń |
| `--quick` | tak szybko, jak to możliwe, ograniczając proces rozumowania |
