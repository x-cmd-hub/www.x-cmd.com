---
url: /es/mod/dns/cookbook-1.md
---

# x dns - Gestor del sistema de nombres de dominio (DNS)

El módulo `x dns` ofrece un conjunto de útiles herramientas de línea de comandos para gestionar la configuración de tu sistema de nombres de dominio (DNS). Con comandos sencillos puedes ver la configuración DNS actual, listar las direcciones DNS disponibles y actualizar la caché DNS.

## Ver la configuración DNS actual

Usa el comando `x dns` o `x dns current` para ver rápidamente la configuración DNS actual de tu sistema:

```bash
x dns
```

O bien

```bash
x dns current
```

Este comando muestra información como las direcciones de los servidores DNS que tu sistema está usando ahora mismo.


## Listar las direcciones DNS disponibles

Usa el comando `x dns ls` para listar todas las direcciones DNS disponibles en el sistema:

```bash
x dns ls
```

Este comando muestra los resultados en formato de tabla por defecto. Con los siguientes parámetros puedes mostrarlos en otros formatos:

::::ul
:::: li `--json`: Mostrar los resultados en formato JSON.
:::: li `--yml`: Mostrar los resultados en formato YAML.
:::: li `--csv`: Mostrar los resultados en formato CSV.
::::

Por ejemplo, para mostrar los resultados en formato JSON:

```bash
x dns ls --json
```

::: tip
El parámetro `--json` facilita procesar los resultados dentro de scripts.
:::


::::
::::
::::

## Actualizar la caché DNS

Usa el comando `x dns refresh` para actualizar la caché DNS del sistema:

```bash
x dns refresh
```

Esta operación hace que tu sistema use los registros DNS más recientes.


## Configurar el DNS (TODO)

El comando `x dns set` está en desarrollo. Las versiones futuras incorporarán la función de configurar el DNS.


## Más información

Visita nuestra página principal para saber más: [https://x-cmd.com](https://x-cmd.com)


## Ejemplos

Aquí tienes algunos ejemplos del comando `x dns` y su salida (la salida puede variar según el sistema):

**(Suponiendo que el sistema usa 8.8.8.8 y 8.8.4.4 como servidores DNS)**

**`x dns` o `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls`:**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(Nota: las salidas de ejemplo anteriores son solo de referencia. La salida real puede variar según la configuración de tu sistema.)**
