---
url: /es/mod/worker/run.md
---
# x worker run

Iniciar un proceso worker en segundo plano


::: tip
¿Tienes un script de larga duración? Asígnale un nombre con --name y ejecútalo en segundo plano; los registros se guardan automáticamente en runner.$name
:::


## Uso

```sh
x worker run [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres |
| `--name` |  | Especificar el nombre del worker |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--` | Separador entre las opciones y el comando a ejecutar |
