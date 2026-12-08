---
url: /pl/mod/npm.md
---
# x npm

Menedżer pakietów Node


::: info Rozszerza podkomendę i opcje polecenia 'npm'.
Zobacz oficjalną stronę https://docs.npmjs.com.

Więcej informacji: `x npm help`.
:::


## Użycie

```sh
x npm [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza polecenie `npm` i jego opcje |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | Szukaj informacji o npm za pomocą DuckDuckGo |
| [x npm ddgoai](#x-npm-ddgoai) | Podsumuj listę treści o npm za pomocą DuckDuckGo i modułu AI |
| [x npm install](#x-npm-install) | Zainstaluj pakiet npm i jego zależności |


### x npm ddgo

Szukaj informacji o npm za pomocą DuckDuckGo


- **Przykłady**:

Szukaj pakietu npm do generowania changelogu

```sh
x npm : gen changelong package
```

- **Użycie**:

```sh
x npm ddgo|: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Słowo kluczowe wyszukiwania |


### x npm ddgoai

Podsumuj listę treści o npm za pomocą DuckDuckGo i modułu AI


- **Przykłady**:

Podsumuj listę treści o narzędziu npm git hooks za pomocą modułów ddgo i ai

```sh
x npm :: git hooks tool
```

- **Użycie**:

```sh
x npm ddgoai|:: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Słowo kluczowe docelowe |


### x npm install

Zainstaluj pakiet npm i jego zależności


- **Użycie**:

```sh
x npm install|i [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--nv` | Włącz interaktywny wybór zależności npm |
