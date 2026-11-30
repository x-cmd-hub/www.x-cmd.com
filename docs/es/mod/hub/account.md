---
url: /es/mod/hub/account.md
---
# x hub account

Gestión de la cuenta — ver información, renombrar, vincular, mejorar el plan

## Ejemplos

Ver información de la cuenta (nombre, región, correo electrónico, plan, uso de almacenamiento)

```sh
x hub account info
```

Iniciar sesión/registrar la cuenta

```sh
x hub account login
```

Iniciar sesión con correo electrónico

```sh
x hub account login email <email>
```

Renombrar la cuenta

```sh
x hub account rename <new_name>
```

Vincular correo electrónico

```sh
x hub account bind email <email>
```

Mejorar el plan de la cuenta

```sh
x hub account upgrade --plan <plan>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Iniciar sesión/registrar la cuenta; registro automático si no existe |
| [x hub account logout](#x-hub-account-logout) | Cerrar sesión, borrar el token y las claves locales |
| [x hub account info](#x-hub-account-info) | Ver información de la cuenta (nombre, región, correo electrónico, plan) y uso del almacenamiento en la nube |
| [x hub account rename](#x-hub-account-rename) | Renombrar la cuenta |
| [x hub account upgrade](#x-hub-account-upgrade) | Mejorar el plan de la cuenta (starter / pro, mensual o anual) |
| [x hub account bind](#x-hub-account-bind) | Vincular correo electrónico, permite iniciar sesión con correo electrónico tras vincularlo |
| [x hub account delete](#x-hub-account-delete) | Eliminar la cuenta (irreversible) |


### x hub account login

Iniciar sesión/registrar la cuenta; registro automático si no existe



::: tip Flujo de inicio de sesión para agentes de IA:
1. Ejecutar `x hub login`
2. Leer la URL=xxx de la salida
3. Enviar la URL al usuario y pedirle que la abra en un navegador y complete la autorización (no hace falta que el usuario confirme, el programa consulta automáticamente)
4. Esperar a que aparezca STATUS=success en la salida, lo que indica que el inicio de sesión se completó

Si la consulta automática expira o se interrumpe (STATUS=timeout), ejecuta

`x hub login verify` después de que el usuario complete la autorización para volver a comprobarlo:

STATUS=success significa que el inicio de sesión se completó, STATUS=pending significa que la

autorización del navegador aún no se ha completado.
:::


- **Ejemplos**:

Iniciar sesión/registrarse, los agentes de IA pueden ejecutarlo directamente

```sh
x hub login
```

Iniciar sesión con GitHub

```sh
x hub login github
```

Iniciar sesión con correo electrónico

```sh
x hub login email <email>
```

Iniciar sesión con WeChat, definir la expiración (p. ej., 1d, 7d)

```sh
x hub login --expire <duration> wechat
```

Inicio de sesión con correo electrónico con expiración y región personalizadas

```sh
x hub login --expire <duration> --region <region> email <email>
```

Comprobar manualmente si el inicio de sesión se completó (volver a comprobar tras salir la consulta automática)

```sh
x hub login verify
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | Inicio de sesión con código QR de WeChat |
| [x hub account login wechat](#x-hub-account-login-wechat) | Inicio de sesión de WeChat mediante la página web |
| [x hub account login github](#x-hub-account-login-github) | Inicio de sesión de GitHub mediante la página web |
| [x hub account login email](#x-hub-account-login-email) | Inicio de sesión con correo electrónico (requiere vincular el correo previamente) |
| [x hub account login verify](#x-hub-account-login-verify) | Comprobar manualmente si el inicio de sesión se completó (usar después de que salga la consulta automática) |


### x hub account login wxqr

Inicio de sesión con código QR de WeChat


- **Uso**:

```sh
x hub account login wxqr
```

### x hub account login wechat

Inicio de sesión de WeChat mediante la página web


- **Uso**:

```sh
x hub account login wechat
```

### x hub account login github

Inicio de sesión de GitHub mediante la página web


- **Uso**:

```sh
x hub account login github
```

### x hub account login email

Inicio de sesión con correo electrónico (requiere vincular el correo previamente)


- **Uso**:

```sh
x hub account login email
```

### x hub account login verify

Comprobar manualmente si el inicio de sesión se completó (usar después de que salga la consulta automática)


- **Uso**:

```sh
x hub account login verify <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ticket de inicio de sesión (opcional, por defecto el ticket de la última consulta) |


### x hub account logout

Cerrar sesión, borrar el token y las claves locales


- **Uso**:

```sh
x hub account logout
```

### x hub account info

Ver información de la cuenta (nombre, región, correo electrónico, plan) y uso del almacenamiento en la nube


- **Uso**:

```sh
x hub account info
```

### x hub account rename

Renombrar la cuenta


- **Uso**:

```sh
x hub account rename <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nuevo nombre de cuenta [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Mejorar el plan de la cuenta (starter / pro, mensual o anual)


- **Uso**:

```sh
x hub account upgrade
```

### x hub account bind

Vincular correo electrónico, permite iniciar sesión con correo electrónico tras vincularlo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | Vincular correo electrónico |


### x hub account bind email

Vincular correo electrónico


- **Uso**:

```sh
x hub account bind email <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección de correo electrónico |


### x hub account delete

Eliminar la cuenta (irreversible)


- **Uso**:

```sh
x hub account delete
```