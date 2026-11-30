---
url: /de/mod/clawhub/account.md
---
# x clawhub account

Kontoverwaltung (whoami/login/logout)

## Beispiele

Prüfen, ob angemeldet ist

```sh
x clawhub is-login
```

Informationen zum aktuell angemeldeten Konto anzeigen

```sh
x clawhub account whoami
```

Mit Token anmelden

```sh
x clawhub account login clh_xxxx
```

Abmelden und lokales Token löschen

```sh
x clawhub account logout
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Prüfen, ob angemeldet ist (gibt 0 zurück, wenn angemeldet, sonst 1) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | Informationen zum aktuell angemeldeten Konto anzeigen |
| [x clawhub account login](#x-clawhub-account-login) | Beim ClawHub-Konto anmelden |
| [x clawhub account logout](#x-clawhub-account-logout) | Konto abmelden, lokales Token löschen |


### x clawhub account is-login

Prüfen, ob angemeldet ist (gibt 0 zurück, wenn angemeldet, sonst 1)


- **Verwendung**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

Informationen zum aktuell angemeldeten Konto anzeigen


- **Verwendung**:

```sh
x clawhub account whoami
```

### x clawhub account login

Beim ClawHub-Konto anmelden


- **Beispiele**:

Anmeldung bei ClawHub mit Bearer-Token

```sh
x clawhub login clh_xxxx
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Anmeldung mit Bearer-Token |


### x clawhub account login token

Anmeldung mit Bearer-Token


- **Verwendung**:

```sh
x clawhub account login token <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ClawHub Bearer-Token (beginnt mit clh_) |


### x clawhub account logout

Konto abmelden, lokales Token löschen


- **Verwendung**:

```sh
x clawhub account logout
```