---
url: /pl/mod/tea/user.md
---
# x tea user

zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Pokaż informacje o użytkowniku |
| [x tea user repo](#x-tea-user-repo) | Zarządzanie repozytoriami użytkownika |
| [x tea user email](#x-tea-user-email) | Wypisz adresy e-mail bieżącego użytkownika |


### x tea user info

Pokaż informacje o użytkowniku


- **Przykłady**:

Pokaż informacje o bieżącym użytkowniku

```sh
x tea user info
```

Pokaż informacje o użytkowniku &lt;username&gt;

```sh
x tea user info <username>
```

- **Użycie**:

```sh
x tea user info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | login użytkownika |


### x tea user repo

Zarządzanie repozytoriami użytkownika


- **Przykłady**:

Wypisz repozytoria bieżącego użytkownika przy użyciu interaktywnego interfejsu

```sh
x tea user repo ls
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Pokaż repozytoria użytkownika w interaktywnym interfejsie |
| [x tea user repo ll](#x-tea-user-repo-ll) | Wypisz repozytoria użytkownika |
| [x tea user repo create](#x-tea-user-repo-create) | Utwórz repozytorium dla bieżącego użytkownika |


### x tea user repo ls

Pokaż repozytoria użytkownika w interaktywnym interfejsie


- **Użycie**:

```sh
x tea user repo ls
```

### x tea user repo ll

Wypisz repozytoria użytkownika


- **Użycie**:

```sh
x tea user repo ll
```

### x tea user repo create

Utwórz repozytorium dla bieżącego użytkownika


- **Użycie**:

```sh
x tea user repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x tea user email

Wypisz adresy e-mail bieżącego użytkownika


- **Użycie**:

```sh
x tea user email
```