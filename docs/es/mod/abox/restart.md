---
url: /es/mod/abox/restart.md
---
# x abox restart

Reiniciar el contenedor abox especificado


::: tip
Si no se especifica un nombre de contenedor, se reinicia por defecto el contenedor llamado "abox-0".
:::


## Ejemplos

Reiniciar el contenedor predeterminado abox-0

```sh
x abox restart
```

Reiniciar el contenedor llamado mybox

```sh
x abox restart mybox
```

## Uso

```sh
x abox restart <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor (opcional, por defecto abox-0) |
