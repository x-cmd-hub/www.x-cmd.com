---
url: /pl/mod/gl/user.md
---
# x gl user

Zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Pokaż informacje o użytkowniku |
| [x gl user email](#x-gl-user-email) | Pobierz e-mail bieżącego użytkownika |
| [x gl user ssh](#x-gl-user-ssh) | Zarządzanie kluczami SSH użytkownika |
| [x gl user gpg](#x-gl-user-gpg) | Zarządzanie kluczami GPG użytkownika |
| [x gl user repo](#x-gl-user-repo) | Zarządzanie repozytoriami użytkownika |


### x gl user info

Pokaż informacje o użytkowniku


- **Użycie**:

```sh
x gl user info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; lub .id=&lt;user_id&gt; (puste oznacza bieżącego użytkownika) |


### x gl user email

Pobierz e-mail bieżącego użytkownika


- **Użycie**:

```sh
x gl user email
```

### x gl user ssh

Zarządzanie kluczami SSH użytkownika


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | Wypisz publiczne klucze SSH użytkownika |
| [x gl user ssh info](#x-gl-user-ssh-info) | Wyświetl informacje o publicznym kluczu SSH |
| [x gl user ssh create](#x-gl-user-ssh-create) | Utwórz publiczny klucz SSH dla użytkownika |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Usuń publiczny klucz SSH użytkownika |


### x gl user ssh ls

Wypisz publiczne klucze SSH użytkownika


- **Użycie**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Wyświetl informacje o publicznym kluczu SSH


- **Użycie**:

```sh
x gl user ssh info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza SSH |


### x gl user ssh create

Utwórz publiczny klucz SSH dla użytkownika


- **Użycie**:

```sh
x gl user ssh create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Publiczny klucz SSH. stdin ("-") |


### x gl user ssh rm

Usuń publiczny klucz SSH użytkownika


- **Użycie**:

```sh
x gl user ssh rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza SSH |


### x gl user gpg

Zarządzanie kluczami GPG użytkownika


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | Wypisz klucze GPG użytkownika |
| [x gl user gpg info](#x-gl-user-gpg-info) | Wyświetl informacje o kluczu GPG |
| [x gl user gpg create](#x-gl-user-gpg-create) | Utwórz klucz GPG dla użytkownika |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | Usuń klucz GPG użytkownika |


### x gl user gpg ls

Wypisz klucze GPG użytkownika


- **Użycie**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Wyświetl informacje o kluczu GPG


- **Użycie**:

```sh
x gl user gpg info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza GPG |


### x gl user gpg create

Utwórz klucz GPG dla użytkownika


- **Użycie**:

```sh
x gl user gpg create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz GPG. stdin ("-") |


### x gl user gpg rm

Usuń klucz GPG użytkownika


- **Użycie**:

```sh
x gl user gpg rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza GPG |


### x gl user repo

Zarządzanie repozytoriami użytkownika


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | Wypisz repozytoria użytkownika |


### x gl user repo ls

Wypisz repozytoria użytkownika


- **Użycie**:

```sh
x gl user repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka użytkownika (domyślnie uwierzytelniony użytkownik) |
