---
url: /es/mod/abox/stop.md
---
# x abox stop

Detener el contenedor abox especificado


::: tip
Si no se especifica un nombre de contenedor, se detiene por defecto el contenedor llamado "abox-0".
:::


## Ejemplos

Detener el contenedor predeterminado abox-0

```sh
x abox stop
```

Detener el contenedor llamado mybox

```sh
x abox stop mybox
```

## Uso

```sh
x abox stop <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
