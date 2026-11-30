---
url: /es/mod/clawhub/account.md
---
# x clawhub account

Gestión de cuentas (whoami/login/logout)

## Ejemplos

Comprobar si la sesión está iniciada

```sh
x clawhub is-login
```

Ver información de la cuenta con sesión iniciada

```sh
x clawhub account whoami
```

Iniciar sesión con token

```sh
x clawhub account login clh_xxxx
```

Cerrar sesión y borrar el token local

```sh
x clawhub account logout
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | Comprobar si la sesión está iniciada (devuelve 0 si está iniciada, 1 en caso contrario) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | Ver información de la cuenta con sesión iniciada |
| [x clawhub account login](#x-clawhub-account-login) | Iniciar sesión en la cuenta de ClawHub |
| [x clawhub account logout](#x-clawhub-account-logout) | Cerrar sesión en la cuenta y borrar el token local |


### x clawhub account is-login

Comprobar si la sesión está iniciada (devuelve 0 si está iniciada, 1 en caso contrario)


- **Uso**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

Ver información de la cuenta con sesión iniciada


- **Uso**:

```sh
x clawhub account whoami
```

### x clawhub account login

Iniciar sesión en la cuenta de ClawHub


- **Ejemplos**:

Iniciar sesión en ClawHub con un token Bearer

```sh
x clawhub login clh_xxxx
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Iniciar sesión con un token Bearer |


### x clawhub account login token

Iniciar sesión con un token Bearer


- **Uso**:

```sh
x clawhub account login token <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Token Bearer de ClawHub (comienza con clh_) |


### x clawhub account logout

Cerrar sesión en la cuenta y borrar el token local


- **Uso**:

```sh
x clawhub account logout
```