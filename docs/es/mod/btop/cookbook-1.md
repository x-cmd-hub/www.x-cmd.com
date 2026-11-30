---
url: /es/mod/btop/cookbook-1.md
---

# x btop - Supervisión de recursos del sistema en tiempo real

## Introducción

El módulo `x btop` ofrece una forma cómoda de vigilar los recursos de tu sistema: CPU, memoria, disco, red y procesos. Prioriza el comando `btop` instalado localmente. Si `btop` no está instalado en tu sistema, `x btop` lo descarga y lo ejecuta automáticamente mediante `pixi` (Linux/macOS) o `scoop` (Windows): no hace falta instalarlo a mano ni se toca tu entorno.

## Inicio rápido

Basta con ejecutar el siguiente comando para arrancar `btop`:

::::ul
::: li Inicia `x btop`

```bash
x btop
```
:::

::::

Esto lanza `btop` y muestra el uso de los recursos del sistema en tiempo real. Puedes interactuar con `btop` con el ratón o el teclado para ver información más detallada.


### Ejecuta los comandos de btop directamente

Puedes pasar argumentos directamente a `btop` con el parámetro `--`:

::::ul
::: li Pasa flags a `btop` con `--`

```bash
x btop -- -h  # Equivale a ejecutar btop -h, muestra la ayuda
```
:::

::::

Así puedes usar todas las funciones y opciones de `btop`.


### Mejoras previstas

Queremos añadir más funciones en el futuro, por ejemplo:

::::ul
:::li **Configuración propia:** Permite que los usuarios personalicen la visualización y los parámetros de `btop`.
:::li **Exportación de datos:** Exporta los datos de monitorización de `btop` a archivos.
:::



:::
::::

## Integración con otras herramientas

`x btop` se integra de forma natural con otros módulos de `x-cmd`. Por ejemplo, puedes combinar la salida de `x btop` con otras herramientas para construir soluciones de monitorización y análisis más potentes.


## Resumen

`x btop` es una forma sencilla y a la vez potente de vigilar los recursos de tu sistema. tengas o no `btop` instalado en tu sistema, puedes obtener información del sistema en tiempo real sin esfuerzo. Te animamos a probar `x btop` y explorar sus funciones.
