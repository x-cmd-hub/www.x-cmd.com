---
url: /pl/mod/webtop/home.md
---
# x webtop home

Zarządzanie mapowaniem katalogu HOME dla kontenera webtop

## Przykłady

Pokaż mi zmapowaną ścieżkę katalogu HOME kontenera webtop

```sh
x webtop home get
```

Przejdź do katalogu HOME zmapowanego na kontener x-webtop-40000

```sh
x webtop home cd x-webtop-40000
```

Usuń mapowanie katalogu HOME kontenera x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop home get](#x-webtop-home-get) | Pokaż mi zmapowaną ścieżkę katalogu HOME kontenera webtop |
| [x webtop home cd](#x-webtop-home-cd) | Przejdź do katalogu HOME zmapowanego na kontener webtop |
| [x webtop home ls](#x-webtop-home-ls) | Sprawdź katalog HOME zmapowany na kontener webtop (aplikacje interaktywne są włączone domyślnie) |
| [x webtop home rm](#x-webtop-home-rm) | Usuń mapowanie katalogu HOME z kontenera webtop |


### x webtop home get

Pokaż mi zmapowaną ścieżkę katalogu HOME kontenera webtop


- **Użycie**:

```sh
x webtop home get
```

### x webtop home cd

Przejdź do katalogu HOME zmapowanego na kontener webtop


- **Użycie**:

```sh
x webtop home cd <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Kontenery webtop |


### x webtop home ls

Sprawdź katalog HOME zmapowany na kontener webtop (aplikacje interaktywne są włączone domyślnie)


- **Użycie**:

```sh
x webtop home ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--app` | Włącz aplikację interaktywną |
| `--raw` | Pokaż oryginalne dane |


### x webtop home rm

Usuń mapowanie katalogu HOME z kontenera webtop


- **Użycie**:

```sh
x webtop home rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Kontenery webtop |
