---
url: /pl/mod/fjo/user.md
---
# x fjo user

Zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Pokaż informacje o użytkowniku |
| [x fjo user repo](#x-fjo-user-repo) | Zarządzanie repozytoriami użytkownika |
| [x fjo user email](#x-fjo-user-email) | Wypisz adresy e-mail bieżącego użytkownika |


### x fjo user info

Pokaż informacje o użytkowniku


- **Przykłady**:

Pokaż informacje o bieżącym użytkowniku

```sh
x fjo user info
```

Pokaż informacje o użytkowniku &lt;username&gt;

```sh
x fjo user info <username>
```

- **Użycie**:

```sh
x fjo user info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | login użytkownika |


### x fjo user repo

Zarządzanie repozytoriami użytkownika


- **Przykłady**:

Wypisz repozytoria bieżącego użytkownika w interaktywnym UI

```sh
x fjo user repo ls
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | Interaktywne UI do przeglądania repozytoriów użytkownika |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | Wypisz repozytoria użytkownika |
| [x fjo user repo create](#x-fjo-user-repo-create) | Utwórz repozytorium dla bieżącego użytkownika |


### x fjo user repo ls

Interaktywne UI do przeglądania repozytoriów użytkownika


- **Użycie**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

Wypisz repozytoria użytkownika


- **Użycie**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Utwórz repozytorium dla bieżącego użytkownika


- **Użycie**:

```sh
x fjo user repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x fjo user email

Wypisz adresy e-mail bieżącego użytkownika


- **Użycie**:

```sh
x fjo user email
```