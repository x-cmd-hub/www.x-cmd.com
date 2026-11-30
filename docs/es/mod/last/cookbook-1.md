---
url: /es/mod/last/cookbook-1.md
---

# x last - Ver los registros de inicio y cierre de sesión y de reinicios del sistema

El comando `x last` sirve para ver los registros recientes de inicio y cierre de sesión de los usuarios, así como los reinicios del sistema. Admite varios formatos de salida (JSON, CSV) y vistas (vista de árbol), lo que te permite revisar y analizar la información de inicio y cierre de sesión de un vistazo.

## Inicio rápido

Estos son algunos ejemplos habituales del comando `x last`:

::::ul
:::li Ver los registros recientes de inicio y cierre de sesión
```bash
x last
```
:::

:::li Ver en formato CSV
```bash
x last --csv
```
:::

:::li Ver en formato JSON
```bash
x last --json
```
:::

:::li Ver los reinicios del sistema
```bash
x last --reboot
```
:::

:::li Agrupar por reinicio y mostrar en vista de árbol
```bash
x last --tree
```
:::
::::

## Formatos de salida y vistas

El comando `x last` admite los siguientes formatos de salida y vistas:

::::ul
:::li Formato predeterminado
Muestra las horas de inicio y cierre de sesión, los nombres de usuario y otra información en un formato de tabla fácil de leer
:::

:::li Formato JSON (`--json`)
Emite los datos en formato JSON para que sea fácil procesarlos y analizarlos desde un programa
:::

:::li Formato CSV (`--csv`)
Emite los datos en formato CSV para importarlos fácilmente en una hoja de cálculo
:::

:::li Vista de árbol (`--tree`)
Agrupa los registros de inicio y cierre de sesión por reinicio del sistema y los muestra en una estructura de árbol, dejando clara la actividad de inicio de sesión de cada ciclo de reinicio
:::
::::

## Uso con otros comandos

El comando `x last` se puede combinar con otros comandos de `x-cmd`. Por ejemplo, puedes combinarlo con `x grep` para filtrar los registros de inicio de sesión de usuarios concretos.

::: tip
Combinarlo con `x grep` te permite localizar rápidamente el historial de inicio de sesión de un usuario concreto
:::

## Más información

El comando `x last` ofrece un conjunto de funciones amplio para ayudarte a entender mejor la actividad de inicio de sesión del sistema. Puedes visitar [https://x-cmd.com](https://x-cmd.com) para más información.
