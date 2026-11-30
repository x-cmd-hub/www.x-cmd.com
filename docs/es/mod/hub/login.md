---
url: /es/mod/hub/login.md
---
# x hub login

Iniciar sesión / registrar cuenta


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


## Ejemplos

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

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | Inicio de sesión con código QR de WeChat |
| [x hub login wechat](#x-hub-login-wechat) | Inicio de sesión de WeChat mediante la página web |
| [x hub login github](#x-hub-login-github) | Inicio de sesión de GitHub mediante la página web |
| [x hub login email](#x-hub-login-email) | Inicio de sesión con correo electrónico (requiere vincular el correo previamente) |
| [x hub login verify](#x-hub-login-verify) | Comprobar manualmente si el inicio de sesión se completó (usar después de que salga la consulta automática) |


### x hub login wxqr

Inicio de sesión con código QR de WeChat


- **Uso**:

```sh
x hub login wxqr
```

### x hub login wechat

Inicio de sesión de WeChat mediante la página web


- **Uso**:

```sh
x hub login wechat
```

### x hub login github

Inicio de sesión de GitHub mediante la página web


- **Uso**:

```sh
x hub login github
```

### x hub login email

Inicio de sesión con correo electrónico (requiere vincular el correo previamente)


- **Uso**:

```sh
x hub login email
```

### x hub login verify

Comprobar manualmente si el inicio de sesión se completó (usar después de que salga la consulta automática)


- **Uso**:

```sh
x hub login verify <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ticket de inicio de sesión (opcional, por defecto el ticket de la última consulta) |
