---
url: /es/mod/abox/tmux.md
---
# x abox tmux

Conectarse al contenedor mediante tmux


::: tip Inicia una sesión tmux en el contenedor, adecuada para tareas interactivas de larga duración.
Si no se especifica un nombre de contenedor, se conecta por defecto al contenedor llamado "abox-0".
:::


## Ejemplos

Conectarse al contenedor predeterminado mediante tmux

```sh
x abox tmux
```

Conectarse al contenedor llamado mybox mediante tmux (forma abreviada)

```sh
x abox t mybox
```

Conectarse al contenedor llamado mybox mediante tmux e iniciar una sesión tmux llamada claude

```sh
x abox t mybox:claude
```

## Uso

```sh
x abox tmux|t <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
