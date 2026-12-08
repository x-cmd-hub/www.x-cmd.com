---
url: /pl/mod/gddy/domain.md
---
# x gddy domain

Zarządzanie domenami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | ID kupującego, którego domeny mają zostać pobrane |
| [x gddy domain available](#x-gddy-domain-available) | Sprawdź, czy podana domena jest dostępna (do korzystania z tego API konto musi mieć co najmniej 20 domen) |
| [x gddy domain info](#x-gddy-domain-info) | Pobierz szczegóły podanej domeny |
| [x gddy domain record](#x-gddy-domain-record) | zarządzanie rekordami |


### x gddy domain ls

ID kupującego, którego domeny mają zostać pobrane


- **Użycie**:

```sh
x gddy domain ls
```

### x gddy domain available

Sprawdź, czy podana domena jest dostępna (do korzystania z tego API konto musi mieć co najmniej 20 domen)


- **Użycie**:

```sh
x gddy domain available <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa domeny, której dostępność ma zostać sprawdzona |


### x gddy domain info

Pobierz szczegóły podanej domeny


- **Użycie**:

```sh
x gddy domain info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa domeny, której szczegóły mają zostać pobrane |


### x gddy domain record

zarządzanie rekordami


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | Dodaj podane rekordy DNS do podanej domeny |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | Pobierz rekordy DNS podanej domeny za pomocą interaktywnego UI |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | Pobierz rekordy DNS podanej domeny jako tabelę terminala |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | Edytuj podaną domenę o podanym typie i nazwie |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | Usuń wszystkie rekordy DNS podanej domeny o podanym typie i nazwie |


### x gddy domain record add

Dodaj podane rekordy DNS do podanej domeny


- **Użycie**:

```sh
x gddy domain record add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Domena, do której zostaną dodane rekordy DNS |


### x gddy domain record ls

Pobierz rekordy DNS podanej domeny za pomocą interaktywnego UI


- **Użycie**:

```sh
x gddy domain record ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Domena, której rekordy DNS mają zostać pobrane |


### x gddy domain record ll

Pobierz rekordy DNS podanej domeny jako tabelę terminala


- **Użycie**:

```sh
x gddy domain record ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Domena, której rekordy DNS mają zostać pobrane |


### x gddy domain record edit

Edytuj podaną domenę o podanym typie i nazwie


- **Użycie**:

```sh
x gddy domain record edit <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Domena, której rekordy DNS mają zostać zmienione |


### x gddy domain record rm

Usuń wszystkie rekordy DNS podanej domeny o podanym typie i nazwie


- **Użycie**:

```sh
x gddy domain record rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Domena, której rekordy DNS mają zostać usunięte |
