---
url: /es/mod/worker/stop.md
---
# x worker stop

Detener el proceso worker especificado y eliminar su archivo de estado


::: tip
¿El proceso se cuelga? Aumenta --timeout (3s por defecto); tras el tiempo límite se envía SIGKILL. Los registros y los archivos cmd se conservan
:::


## Uso

```sh
x worker stop [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres |
| `--name` |  | Especificar el nombre del worker |
| `--timeout` |  | Segundos de espera para SIGTERM antes de forzar SIGKILL |
