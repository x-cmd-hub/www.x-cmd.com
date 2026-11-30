---
url: /es/mod/id.md
---
# x id

Versión mejorada del comando `id` con salida estructurada y en color.

Muestra el UID, el GID y los grupos a los que pertenece el usuario en un formato legible.

La salida está estructurada para facilitar la visualización y el filtrado con grep.



Detecta automáticamente la TTY y desactiva los colores cuando la salida se redirige a una tubería.

Recurre al comando `id` nativo para opciones desconocidas.


::: tip Campos de salida:
- uid: ID y nombre de usuario
- gid: ID y nombre del grupo principal
- groups: Todos los grupos suplementarios
:::


## Ejemplos

Mostrar el UID, el GID y los grupos del usuario actual (con color)

```sh
x id
```

Mostrar la identidad de un usuario específico

```sh
x id root
```

Ejecutar el comando id nativo con argumentos

```sh
x id --exec -u
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x id cat](/es/mod/id/cat.md) | Mostrar la identidad del usuario con formato (predeterminado) |
| [x id uid](/es/mod/id/uid.md) | Mostrar solo el UID numérico |
| [x id uid_](/es/mod/id/uid_.md) | Mostrar el resultado del UID en la variable x_ |
| [x id gid](/es/mod/id/gid.md) | Mostrar solo el GID numérico |
| [x id gid_](/es/mod/id/gid_.md) | Mostrar el resultado del GID en la variable x_ |
