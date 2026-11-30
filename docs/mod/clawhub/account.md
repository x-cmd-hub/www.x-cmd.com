---
url: /mod/clawhub/account.md
---
# x clawhub account

Account management (whoami/login/logout)

## Examples

Check if logged in

```sh
x clawhub is-login
```

View current logged-in account information

```sh
x clawhub account whoami
```

Login with token

```sh
x clawhub account login clh_xxxx
```

Logout and clear local token

```sh
x clawhub account logout
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Check if logged in (returns 0 if logged in, 1 otherwise) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | View current logged-in account information |
| [x clawhub account login](#x-clawhub-account-login) | Login to ClawHub account |
| [x clawhub account logout](#x-clawhub-account-logout) | Logout account, clear local token |


### x clawhub account is-login

Check if logged in (returns 0 if logged in, 1 otherwise)


- **Usage**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

View current logged-in account information


- **Usage**:

```sh
x clawhub account whoami
```

### x clawhub account login

Login to ClawHub account


- **Examples**:

Login to ClawHub with Bearer token

```sh
x clawhub login clh_xxxx
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Login with Bearer token |


### x clawhub account login token

Login with Bearer token


- **Usage**:

```sh
x clawhub account login token <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ClawHub Bearer token (starts with clh_) |


### x clawhub account logout

Logout account, clear local token


- **Usage**:

```sh
x clawhub account logout
```