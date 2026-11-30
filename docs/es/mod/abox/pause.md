---
url: /es/mod/abox/pause.md
---
# x abox pause

Pausar el contenedor abox especificado


::: tip Al pausar un contenedor se congelan sus procesos sin detenerlo.
Si no se especifica un nombre de contenedor, se pausa por defecto el contenedor llamado "abox-0".
:::


## Ejemplos

Pausar el contenedor predeterminado

```sh
x abox pause
```

Pausar el contenedor llamado mybox

```sh
x abox pause mybox
```

## Uso

```sh
x abox pause <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
