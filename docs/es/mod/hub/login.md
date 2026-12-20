---
url: /es/mod/hub/login.md
---
# x hub login

Iniciar sesión / registrar cuenta


::: tip
Inicio de sesión no bloqueante: enviar la URL mostrada al usuario para autorizar. El TOKEN y la configuración local ya están listos; tras autorizar (hasta 60s), las API y los subcomandos de x hub funcionan directamente - mientras tanto, reintentar ante 401 token_not_active.
:::


## Ejemplos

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

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Abrir el navegador para iniciar sesión y autorizar |
| [x hub login wxqr](#x-hub-login-wxqr) | Código QR de WeChat en la terminal, escanear para iniciar sesión |
| [x hub login email](#x-hub-login-email) | Inicio de sesión por verificación de correo (requiere un correo vinculado) |
| [x hub login agent](#x-hub-login-agent) | No bloqueante: muestra URL y TOKEN y luego sale con la configuración guardada; sigue el HINT mostrado |


### x hub login website

Abrir el navegador para iniciar sesión y autorizar


- **Uso**:

```sh
x hub login website
```

### x hub login wxqr

Código QR de WeChat en la terminal, escanear para iniciar sesión


- **Uso**:

```sh
x hub login wxqr
```

### x hub login email

Inicio de sesión por verificación de correo (requiere un correo vinculado)


- **Uso**:

```sh
x hub login email
```

### x hub login agent

No bloqueante: muestra URL y TOKEN y luego sale con la configuración guardada; sigue el HINT mostrado


- **Uso**:

```sh
x hub login agent
```