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



::: tip
Inicio de sesión no bloqueante: enviar la URL mostrada al usuario para autorizar. El TOKEN y la configuración local ya están listos; tras autorizar (hasta 60s), las API y los subcomandos de x hub funcionan directamente - mientras tanto, reintentar ante 401 token_not_active.
:::


- **Ejemplos**:

Iniciar sesión/registrarse (autenticación unificada), los agentes de IA pueden ejecutarlo directamente

```sh
x hub login
```

Abrir el navegador para autorizar el inicio de sesión (GitHub/WeChat/correo disponibles en el navegador)

```sh
x hub login website
```

Inicio de sesión por código QR de WeChat directamente en la terminal (autenticación del propietario, sin página de consentimiento)

```sh
x hub login wxqr
```

Inicio de sesión directo por verificación de correo (autenticación del propietario, sin página de consentimiento)

```sh
x hub login email <email>
```

Inicio de sesión no bloqueante: muestra URL y TOKEN, configuración guardada, vuelve inmediatamente

```sh
x hub login agent
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Abrir el navegador para iniciar sesión y autorizar |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | Código QR de WeChat en la terminal, escanear para iniciar sesión |
| [x hub account login email](#x-hub-account-login-email) | Inicio de sesión por verificación de correo (requiere un correo vinculado) |
| [x hub account login agent](#x-hub-account-login-agent) | No bloqueante: muestra URL y TOKEN y luego sale con la configuración guardada; sigue el HINT mostrado |


### x hub account login website

Abrir el navegador para iniciar sesión y autorizar


- **Uso**:

```sh
x hub account login website
```

### x hub account login wxqr

Código QR de WeChat en la terminal, escanear para iniciar sesión


- **Uso**:

```sh
x hub account login wxqr
```

### x hub account login email

Inicio de sesión por verificación de correo (requiere un correo vinculado)


- **Uso**:

```sh
x hub account login email
```

### x hub account login agent

No bloqueante: muestra URL y TOKEN y luego sale con la configuración guardada; sigue el HINT mostrado


- **Uso**:

```sh
x hub account login agent
```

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