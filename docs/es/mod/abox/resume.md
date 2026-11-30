---
url: /es/mod/abox/resume.md
---
# x abox resume

Reanudar el contenedor abox especificado


::: tip Reanuda un contenedor pausado y continúa con sus procesos.
Si no se especifica un nombre de contenedor, se reanuda por defecto el contenedor llamado "abox-0".
:::


## Ejemplos

Reanudar el contenedor predeterminado

```sh
x abox resume
```

Reanudar el contenedor llamado mybox

```sh
x abox resume mybox
```

## Uso

```sh
x abox resume <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
