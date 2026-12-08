---
url: /pl/mod/clawhub/account.md
---
# x clawhub account

Zarządzanie kontem (whoami/login/logout)

## Przykłady

Sprawdź, czy zalogowano

```sh
x clawhub is-login
```

Pokaż informacje o aktualnie zalogowanym koncie

```sh
x clawhub account whoami
```

Zaloguj się tokenem

```sh
x clawhub account login clh_xxxx
```

Wyloguj się i usuń lokalny token

```sh
x clawhub account logout
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Sprawdź, czy zalogowano (zwraca 0, gdy zalogowano, w przeciwnym razie 1) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | Pokaż informacje o aktualnie zalogowanym koncie |
| [x clawhub account login](#x-clawhub-account-login) | Zaloguj się na konto ClawHub |
| [x clawhub account logout](#x-clawhub-account-logout) | Wyloguj z konta, usuń lokalny token |


### x clawhub account is-login

Sprawdź, czy zalogowano (zwraca 0, gdy zalogowano, w przeciwnym razie 1)


- **Użycie**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

Pokaż informacje o aktualnie zalogowanym koncie


- **Użycie**:

```sh
x clawhub account whoami
```

### x clawhub account login

Zaloguj się na konto ClawHub


- **Przykłady**:

Logowanie do ClawHub przy użyciu tokenu Bearer

```sh
x clawhub login clh_xxxx
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Logowanie przy użyciu tokenu Bearer |


### x clawhub account login token

Logowanie przy użyciu tokenu Bearer


- **Użycie**:

```sh
x clawhub account login token <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Token Bearer dla ClawHub (zaczyna się od clh_) |


### x clawhub account logout

Wyloguj z konta, usuń lokalny token


- **Użycie**:

```sh
x clawhub account logout
```