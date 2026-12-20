---
url: /pl/mod/hub/account.md
---
# x hub account

Zarządzanie kontem — przegląd informacji, zmiana nazwy, powiązanie, upgrade planu

## Przykłady

Pokaż informacje o koncie (nazwa, region, e-mail, plan, zużycie pamięci)

```sh
x hub account info
```

Zaloguj się / zarejestruj konto

```sh
x hub account login
```

Zaloguj się e-mailem

```sh
x hub account login email <email>
```

Zmień nazwę konta

```sh
x hub account rename <new_name>
```

Przypisz e-mail

```sh
x hub account bind email <email>
```

Zmień plan konta na wyższy

```sh
x hub account upgrade --plan <plan>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Zaloguj się / zarejestruj konto, automatyczna rejestracja, jeśli nie istnieje |
| [x hub account logout](#x-hub-account-logout) | Wyloguj się, usuń lokalny token i klucze |
| [x hub account info](#x-hub-account-info) | Pokaż informacje o koncie (nazwa, region, e-mail, plan) i zużycie pamięci w chmurze |
| [x hub account rename](#x-hub-account-rename) | Zmień nazwę konta |
| [x hub account upgrade](#x-hub-account-upgrade) | Zmień plan konta na wyższy (starter / pro, miesięcznie lub rocznie) |
| [x hub account bind](#x-hub-account-bind) | Przypisz e-mail, po przypisaniu umożliwia logowanie e-mailem |
| [x hub account delete](#x-hub-account-delete) | Usuń konto (nieodwracalne) |


### x hub account login

Zaloguj się / zarejestruj konto, automatyczna rejestracja, jeśli nie istnieje



::: tip
Logowanie bez blokowania: wyświetlony URL wyślij użytkownikowi do autoryzacji. TOKEN i lokalna konfiguracja są już gotowe; po autoryzacji (do 60 s) API i podkomendy x hub działają od razu - do tego czasu ponawiaj przy 401 token_not_active.
:::


- **Przykłady**:

Logowanie/rejestracja konta (ujednolicona autoryzacja), agenci AI mogą uruchomić to bezpośrednio

```sh
x hub login
```

Otwórz przeglądarkę, aby autoryzować logowanie (GitHub/WeChat/e-mail dostępne w przeglądarce)

```sh
x hub login website
```

Logowanie kodem QR WeChat bezpośrednio w terminalu (uwierzytelnienie właściciela, bez strony zgody)

```sh
x hub login wxqr
```

Bezpośrednie logowanie przez weryfikację e-mail (uwierzytelnienie właściciela, bez strony zgody)

```sh
x hub login email <email>
```

Logowanie bez blokowania: wypisuje URL i TOKEN, zapisuje konfigurację i natychmiast wraca

```sh
x hub login agent
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Otwórz przeglądarkę, aby się zalogować i autoryzować |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | Kod QR WeChat w terminalu, zeskanuj, aby się zalogować |
| [x hub account login email](#x-hub-account-login-email) | Logowanie przez weryfikację e-mail (wymaga powiązanego e-maila) |
| [x hub account login agent](#x-hub-account-login-agent) | Bez blokowania: wypisuje URL i TOKEN, a następnie kończy z zapisaną konfiguracją; postępuj zgodnie z wypisanym HINT |


### x hub account login website

Otwórz przeglądarkę, aby się zalogować i autoryzować


- **Użycie**:

```sh
x hub account login website
```

### x hub account login wxqr

Kod QR WeChat w terminalu, zeskanuj, aby się zalogować


- **Użycie**:

```sh
x hub account login wxqr
```

### x hub account login email

Logowanie przez weryfikację e-mail (wymaga powiązanego e-maila)


- **Użycie**:

```sh
x hub account login email
```

### x hub account login agent

Bez blokowania: wypisuje URL i TOKEN, a następnie kończy z zapisaną konfiguracją; postępuj zgodnie z wypisanym HINT


- **Użycie**:

```sh
x hub account login agent
```

### x hub account logout

Wyloguj się, usuń lokalny token i klucze


- **Użycie**:

```sh
x hub account logout
```

### x hub account info

Pokaż informacje o koncie (nazwa, region, e-mail, plan) i zużycie pamięci w chmurze


- **Użycie**:

```sh
x hub account info
```

### x hub account rename

Zmień nazwę konta


- **Użycie**:

```sh
x hub account rename <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nowa nazwa konta [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Zmień plan konta na wyższy (starter / pro, miesięcznie lub rocznie)


- **Użycie**:

```sh
x hub account upgrade
```

### x hub account bind

Przypisz e-mail, po przypisaniu umożliwia logowanie e-mailem


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Przypisz e-mail |


### x hub account bind email

Przypisz e-mail


- **Użycie**:

```sh
x hub account bind email <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres e-mail |


### x hub account delete

Usuń konto (nieodwracalne)


- **Użycie**:

```sh
x hub account delete
```