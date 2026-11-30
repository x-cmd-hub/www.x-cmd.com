---
url: /es/mod/keyring/unlock.md
---
# x keyring unlock

Opcional, desbloqueo real en macOS; en otros sistemas no-op + aviso (gestionado por el demonio)


::: tip
Solo macOS: en otros sistemas los llaveros los desbloquea el demonio / la sesión de inicio de sesión; no hay unlock por CLI. En Linux, secret_service / kwallet se desbloquean solos al iniciar sesión el usuario; Windows CM, al iniciar sesión. Para forzar el desbloqueo, cierra sesión y vuelve a entrar.
:::


## Ejemplos

En macOS pide la contraseña; en otros sistemas no-op + aviso

```sh
x keyring unlock
```

Script de macOS: pasa la contraseña una vez para desbloquear

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Uso

```sh
x keyring unlock
```