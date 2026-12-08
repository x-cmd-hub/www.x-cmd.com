---
url: /pl/mod/cb/user.md
---
# x cb user

Zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Pokaż informacje o użytkowniku |
| [x cb user repo](#x-cb-user-repo) | Zarządzanie repozytoriami użytkownika |
| [x cb user email](#x-cb-user-email) | Wymień adresy e-mail bieżącego użytkownika |


### x cb user info

Pokaż informacje o użytkowniku


- **Przykłady**:

Pokaż informacje o bieżącym użytkowniku

```sh
x cb user info
```

Pokaż informacje o użytkowniku &lt;username&gt;

```sh
x cb user info <username>
```

- **Użycie**:

```sh
x cb user info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | login użytkownika |


### x cb user repo

Zarządzanie repozytoriami użytkownika


- **Przykłady**:

Wymień repozytoria bieżącego użytkownika przy użyciu interaktywnego UI

```sh
x cb user repo ls
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | Interaktywny interfejs do przeglądania repozytoriów użytkownika |
| [x cb user repo ll](#x-cb-user-repo-ll) | Wymień repozytoria użytkownika |
| [x cb user repo create](#x-cb-user-repo-create) | Utwórz repozytorium dla bieżącego użytkownika |


### x cb user repo ls

Interaktywny interfejs do przeglądania repozytoriów użytkownika


- **Użycie**:

```sh
x cb user repo ls
```

### x cb user repo ll

Wymień repozytoria użytkownika


- **Użycie**:

```sh
x cb user repo ll
```

### x cb user repo create

Utwórz repozytorium dla bieżącego użytkownika


- **Użycie**:

```sh
x cb user repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x cb user email

Wymień adresy e-mail bieżącego użytkownika


- **Użycie**:

```sh
x cb user email
```