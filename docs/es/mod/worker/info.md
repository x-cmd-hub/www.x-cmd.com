---
url: /es/mod/worker/info.md
---
# x worker info

Mostrar los detalles del worker


::: tip
La salida incluye PID, hora de inicio y estado (ongoing/done); útil en scripts para comprobar si un worker sigue activo
:::


## Uso

```sh
x worker info [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres |
| `--name` |  | Especificar el nombre del worker |
