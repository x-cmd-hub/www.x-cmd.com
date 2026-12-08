---
url: /pl/mod/gh/user.md
---
# x gh user

zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Pokaż informacje o użytkowniku |
| [x gh user email](#x-gh-user-email) | Wypisz adresy e-mail bieżącego użytkownika |
| [x gh user issue](#x-gh-user-issue) | Wypisz issue użytkownika |
| [x gh user repo](#x-gh-user-repo) | Zarządzanie repozytoriami użytkownika |
| [x gh user ssh](#x-gh-user-ssh) | Zarządzanie publicznymi kluczami SSH użytkownika |
| [x gh user gpg](#x-gh-user-gpg) | Zarządzanie kluczami GPG użytkownika |


### x gh user info

Pokaż informacje o użytkowniku


- **Przykłady**:

Pokaż informacje o bieżącym użytkowniku

```sh
x gh user info
```

Pokaż informacje o użytkowniku &lt;username&gt;

```sh
x gh user info <username>
```

- **Użycie**:

```sh
x gh user info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa logowania użytkownika |


### x gh user email

Wypisz adresy e-mail bieżącego użytkownika


- **Użycie**:

```sh
x gh user email
```

### x gh user issue

Wypisz issue użytkownika


- **Użycie**:

```sh
x gh user issue
```

### x gh user repo

Zarządzanie repozytoriami użytkownika


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | Interaktywny interfejs do wyświetlania repozytoriów użytkownika |
| [x gh user repo ll](#x-gh-user-repo-ll) | Wypisz repozytoria użytkownika |
| [x gh user repo create](#x-gh-user-repo-create) | Utwórz repozytorium dla bieżącego użytkownika |


### x gh user repo ls

Interaktywny interfejs do wyświetlania repozytoriów użytkownika


- **Użycie**:

```sh
x gh user repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa logowania użytkownika |


### x gh user repo ll

Wypisz repozytoria użytkownika


- **Przykłady**:

Wypisz repozytoria bieżącego użytkownika

```sh
x gh user repo ls
```

Wypisz repozytoria użytkownika &lt;username&gt;

```sh
x gh user repo ls <username>
```

- **Użycie**:

```sh
x gh user repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa logowania użytkownika |


### x gh user repo create

Utwórz repozytorium dla bieżącego użytkownika


- **Użycie**:

```sh
x gh user repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa repozytorium |


### x gh user ssh

Zarządzanie publicznymi kluczami SSH użytkownika


- **Przykłady**:

Wypisz publiczne klucze SSH bieżącego użytkownika

```sh
x gh user ssh ls
```

Przekaż klucz publiczny przez stdin, aby utworzyć klucz SSH

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | Wypisz publiczne klucze SSH użytkownika |
| [x gh user ssh create](#x-gh-user-ssh-create) | Utwórz publiczny klucz SSH dla użytkownika |
| [x gh user ssh info](#x-gh-user-ssh-info) | Wyświetl informacje o publicznym kluczu SSH |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Usuń publiczny klucz SSH użytkownika |


### x gh user ssh ls

Wypisz publiczne klucze SSH użytkownika


- **Użycie**:

```sh
x gh user ssh ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj nazwę użytkownika. Domyślnie bieżący użytkownik |


### x gh user ssh create

Utwórz publiczny klucz SSH dla użytkownika


- **Przykłady**:

Utwórz publiczny klucz SSH z tytułem &lt;title&gt;

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Przekaż klucz publiczny przez stdin, aby utworzyć klucz SSH

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Użycie**:

```sh
x gh user ssh create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Publiczny klucz SSH, stdin '-' |


### x gh user ssh info

Wyświetl informacje o publicznym kluczu SSH


- **Użycie**:

```sh
x gh user ssh info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator publicznego klucza SSH (uzyskaj przez `x gh user ssh ls`) |


### x gh user ssh rm

Usuń publiczny klucz SSH użytkownika


- **Użycie**:

```sh
x gh user ssh rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator publicznego klucza SSH (uzyskaj przez `x gh user ssh ls`) |


### x gh user gpg

Zarządzanie kluczami GPG użytkownika


- **Przykłady**:

Wypisz klucze GPG bieżącego użytkownika

```sh
x gh user gpg ls
```

Użyj potoku stdin, aby dodać klucz GPG bieżącemu użytkownikowi

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | Wypisz klucze GPG użytkownika |
| [x gh user gpg create](#x-gh-user-gpg-create) | Utwórz klucz GPG dla użytkownika |
| [x gh user gpg info](#x-gh-user-gpg-info) | Wyświetl informacje o kluczu GPG |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Usuń klucz GPG użytkownika |


### x gh user gpg ls

Wypisz klucze GPG użytkownika


- **Użycie**:

```sh
x gh user gpg ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj nazwę użytkownika. Domyślnie bieżący użytkownik |


### x gh user gpg create

Utwórz klucz GPG dla użytkownika



::: tip * O generowaniu nowego klucza GPG:
https://docs.github.com/pl/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* Format ASCII-armored, na przykład: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Przykłady**:

Dodaj klucz GPG bieżącemu użytkownikowi

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

Użyj potoku stdin, aby dodać klucz GPG bieżącemu użytkownikowi

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Użycie**:

```sh
x gh user gpg create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz GPG w formacie ASCII-armored. stdin(-) |


### x gh user gpg info

Wyświetl informacje o kluczu GPG


- **Użycie**:

```sh
x gh user gpg info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza GPG (uzyskaj przez `x gh user gpg ls`) |


### x gh user gpg rm

Usuń klucz GPG użytkownika


- **Użycie**:

```sh
x gh user gpg rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza GPG (uzyskaj przez `x gh user gpg ls`) |
