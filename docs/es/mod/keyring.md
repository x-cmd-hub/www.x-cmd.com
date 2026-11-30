---
url: /es/mod/keyring.md
---
# x keyring

Nota local cifrada a nivel de sistema: guarda claves / credenciales / información crítica (tokens de API / claves privadas SSH / contraseñas de BD / certificados TLS / cuentas de servicio / cualquier dato sensible que no quieras en texto plano) en el almacén de credenciales cifrado nativo del SO (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager), protegido por la seguridad del sistema, con cifrado en reposo en la máquina local. Accesible entre shells y sesiones sin archivos .env ni historial del shell. El namespace por defecto es x-cmd-&lt;UID&gt;. Para autenticación por acceso / aprobación de red / sincronización entre dispositivos, usa op/bw/vault.


::: tip
Ámbito de uso: local + cifrado a nivel de SO + en reposo = nota cifrada pequeña. Encaja: todo lo que no quieras en texto plano — tokens de API / claves privadas SSH / contraseñas de BD / códigos de recuperación / certificados cliente TLS / cuentas de servicio. No encaja: autenticación por acceso / aprobación de red (`op/bw/vault`) / sincronización entre dispositivos (iCloud Keychain vía `cget/cset/cls`, u otra herramienta).
:::

::: tip
Namespace por UID: `--ns` vale por defecto x-cmd-&lt;UID&gt;. Los scripts con el mismo UID se sobrescriben (gana la última escritura). Para ranuras independientes, asigna un `--ns` a cada uno (p. ej. `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
Entrada de `set`: pasa `printf '%s' "$pw" | x keyring set ...` (evita `echo`, añade salto de línea final), o el prompt silencioso en tty. Contraseña vacía rechazada.
:::

::: tip
Los scripts con el mismo UID pueden volcar todas tus entradas: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. x keyring no bloquea esta capa: el modelo del SO es igual en los tres. No pongas entradas críticas en el llavero del SO; usa op/bw/vault para lo realmente sensible.
:::

::: tip
`lock` / `unlock` solo bloquea de verdad en macOS; en otros sistemas lo gestionan el demonio / la sesión de inicio de sesión, sin CLI. **El flujo principal es el cifrado en reposo; lock/unlock es opcional.**
:::


## Ejemplos

Persistir: escribir el token / la clave privada / la información crítica en la entrada (github, alice) del llavero

```sh
x keyring set github alice
```

Recuperar: $(x keyring get github alice) dentro de un script lee el secreto directamente

```sh
x keyring get github alice
```

Con script: pasa la contraseña por stdin para no dejar texto plano en el historial del shell

```sh
printf '%s' "$pw" | x keyring set github alice
```

Auditar: listar qué entradas he almacenado

```sh
x keyring ls
```

Opcional: bloqueo real del llavero en macOS; Linux / Windows los gestiona el demonio, no-op + aviso

```sh
x keyring lock
```

iCloud Keychain (macOS): igual que `set` pero sincronizado con dispositivos Apple

```sh
x keyring cset github alice
```

Cambio de backend: en Linux SecretService / KWallet, en macOS Keychain

```sh
x keyring backend set secret_service
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x keyring get](/es/mod/keyring/get.md) | Recuperar del llavero una contraseña ya almacenada |
| [x keyring get_](/es/mod/keyring/get_.md) | get orientado a scripts: escribe en una variable; para un ida y vuelta byte a byte dentro de scripts |
| [x keyring set](/es/mod/keyring/set.md) | Escribir una contraseña en el llavero; el namespace por defecto es x-cmd-&lt;UID&gt;. Pasa la contraseña por stdin (o con el prompt silencioso de tty) |
| [x keyring ls](/es/mod/keyring/ls.md) | Listar entradas (UID actual por defecto); la salida es service&lt;TAB&gt;namespace |
| [x keyring rm](/es/mod/keyring/rm.md) | Eliminar una entrada |
| [x keyring lock](/es/mod/keyring/lock.md) | Opcional, bloqueo real en macOS; en otros sistemas no-op + aviso |
| [x keyring unlock](/es/mod/keyring/unlock.md) | Opcional, desbloqueo real en macOS; en otros sistemas no-op + aviso (gestionado por el demonio) |
| [x keyring cget](/es/mod/keyring/cget.md) | Lectura de iCloud Keychain (solo macOS; `c` = cloud): evita el llavero de inicio de sesión y sincroniza entre dispositivos Apple |
| [x keyring cget_](/es/mod/keyring/cget_.md) | cget orientado a scripts: lectura de iCloud Keychain en una variable; para un ida y vuelta byte a byte dentro de scripts |
| [x keyring cset](/es/mod/keyring/cset.md) | Escritura en iCloud Keychain (solo macOS): sincroniza con dispositivos Apple |
| [x keyring cls](/es/mod/keyring/cls.md) | Listado de iCloud Keychain (solo macOS) |
| [x keyring crm](/es/mod/keyring/crm.md) | Eliminación de iCloud Keychain (solo macOS) |
| [x keyring backend](/es/mod/keyring/backend.md) | Cambiar o consultar el backend del SO (keychain / secret_service / kwallet / windows / null) |
