---
url: /es/mod/shortcut/rename.md
---
# x shortcut rename

Renombrar un atajo

## Ejemplos

Renombrar el atajo m a mcli

```sh
x shortcut rename m mcli
```

Renombrar el atajo m a mcli en el sistema darwin

```sh
x shortcut rename --platform darwin m mcli
```

## Uso

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre original del atajo |
| `#2` | Nuevo nombre del atajo |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--platform` |  | Renombrar solo el atajo de una plataforma específica |
