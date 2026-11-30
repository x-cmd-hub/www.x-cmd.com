---
url: /es/mod/keyring/backend.md
---
# x keyring backend

Cambiar o consultar el backend del SO (keychain / secret_service / kwallet / windows / null)


::: tip
Prioridad: variable de entorno &gt; archivo marcador &gt; detección del SO (Darwin = keychain, Linux = secret_service, Windows = Credential Manager local).
:::

::: tip
Backend `windows`: almacena en Windows Credential Manager (`x keyring backend set windows`); la primera llamada tiene ~1 s de arranque en frío, va bien para accesos poco frecuentes.
:::

::: tip
`null` = desactivar el keyring; útil para CI / sandbox.
:::


## Ejemplos

Listar los backends disponibles

```sh
x keyring backend ls
```

Mostrar el backend activo

```sh
x keyring backend get
```

Fijar en secret_service

```sh
x keyring backend set secret_service
```

Fijar en Windows Credential Manager

```sh
x keyring backend set windows
```

Desactivar el llavero por completo (rechaza todas las operaciones)

```sh
x keyring backend set null
```

## Uso

```sh
x keyring backend
```