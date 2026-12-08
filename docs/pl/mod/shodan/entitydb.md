---
url: /pl/mod/shodan/entitydb.md
---
# x shodan entitydb

Pobieranie informacji o spółkach notowanych w USA

## Przykłady

Wymienione spółki amerykańskie

```sh
x shodan entitydb ls
```

Szuka informacji o GOOGL Inc. w bazie danych sieci

```sh
x shodan entitydb search GOOGL
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Wymienione spółki amerykańskie |
| [x shodan entitydb search](#x-shodan-entitydb-search) | Szukaj spółek amerykańskich |


### x shodan entitydb ls

Wymienione spółki amerykańskie


- **Użycie**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

Szukaj spółek amerykańskich


- **Użycie**:

```sh
x shodan entitydb search <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj nazwę spółki lub identyfikator |
