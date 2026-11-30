---
url: /es/mod/keyring/lock.md
---
# x keyring lock

Opcional, bloqueo real en macOS; en otros sistemas no-op + aviso

## Ejemplos

Bloqueo real en macOS; Linux / Windows los gestiona el demonio, no-op + aviso

```sh
x keyring lock
```

Bloqueo de pantalla de Windows (macOS / Linux usan el nativo: Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Uso

```sh
x keyring lock
```