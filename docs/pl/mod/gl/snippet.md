---
url: /pl/mod/gl/snippet.md
---
# x gl snippet

Zarządzanie fragmentami kodu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | Lista wszystkich snippetów |
| [x gl snippet add](#x-gl-snippet-add) | Utwórz nowy snippet |
| [x gl snippet get](#x-gl-snippet-get) | Pobierz pojedynczy snippet |
| [x gl snippet file](#x-gl-snippet-file) | Zwraca surową zawartość pliku jako zwykły tekst |
| [x gl snippet edit](#x-gl-snippet-edit) | Zaktualizuj istniejący snippet |
| [x gl snippet rm](#x-gl-snippet-rm) | Usuń istniejący snippet |
| [x gl snippet public](#x-gl-snippet-public) | Lista wszystkich publicznych snippetów |


### x gl snippet list

Lista wszystkich snippetów


- **Użycie**:

```sh
x gl snippet list|ls
```

### x gl snippet add

Utwórz nowy snippet


- **Użycie**:

```sh
x gl snippet add
```

### x gl snippet get

Pobierz pojedynczy snippet


- **Użycie**:

```sh
x gl snippet get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID snippetu do pobrania |


### x gl snippet file

Zwraca surową zawartość pliku jako zwykły tekst


- **Użycie**:

```sh
x gl snippet file|f <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID snippetu do pobrania |


### x gl snippet edit

Zaktualizuj istniejący snippet


- **Użycie**:

```sh
x gl snippet edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID snippetu do aktualizacji |


### x gl snippet rm

Usuń istniejący snippet


- **Użycie**:

```sh
x gl snippet rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID snippetu do usunięcia |


### x gl snippet public

Lista wszystkich publicznych snippetów


- **Użycie**:

```sh
x gl snippet public|p
```