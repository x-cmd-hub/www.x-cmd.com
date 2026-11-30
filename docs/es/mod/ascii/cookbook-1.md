---
url: /es/mod/ascii/cookbook-1.md
---

# x ascii - Arte ASCII y herramientas

El módulo `x ascii` ofrece una serie de comandos para tareas relacionadas con ASCII: consultar la tabla ASCII, generar texto en arte ASCII, convertir imágenes en arte ASCII, dibujar gráficos de líneas ASCII, renderizar diagramas Mermaid y simular fuegos artificiales en ASCII.

## Consultar la tabla ASCII

Usa el subcomando `table` para consultar la tabla ASCII. Admite varios formatos de salida y puede filtrar rangos de caracteres concretos según lo que necesites.

::::ul
::: li Mostrar la tabla ASCII en CSV

```bash
# Mostrar la tabla ASCII en formato CSV
x ascii table --csv
```

:::
::: li Listar los códigos de las minúsculas

```bash
# Listar los códigos ASCII de todas las minúsculas
x ascii table lower
```

:::
::: li Consultar Ctrl-A

```bash
# Devolver el código ASCII de Ctrl-A
x ascii table ^A
```

:::
::: li Consultar `0x11`

```bash
# Devolver el código ASCII de 0x11
x ascii table 0x11
```

:::
::::

## Generar texto en arte ASCII

El subcomando `cfonts` (o `cfont`) convierte texto en arte ASCII. Puedes personalizar las fuentes, los colores, los colores de fondo y la alineación del texto.

::::ul
::: li Convertir `x-cmd` en arte ASCII

```bash
# Convertir la cadena "x-cmd" en arte ASCII
x ascii cfont x-cmd
```

:::
::: li Degradado `red,blue`

```bash
# Convertir "x-cmd" en arte ASCII con degradado rojo y azul
x ascii cfont x-cmd -g red,blue
```

:::
::: li Fondo rojo y centrado

```bash
# Convertir "x-cmd" en arte ASCII con fondo rojo y alineación centrada
x ascii cfont x-cmd -a center -b red
```

:::
::::

## Convertir imágenes en arte ASCII

El subcomando `imagec` usa `ascii-image-converter` para convertir imágenes en arte ASCII. Debes indicar la ruta del archivo de imagen como argumento.

::::ul
::: li Convertir una imagen en arte ASCII

```bash
# Convertir una imagen en arte ASCII (sustituye <image_path> por tu ruta)
x ascii imagec <image_path>
```

:::
::::

::: tip
Sustituye `<image_path>` por la ruta real de tu archivo de imagen. Se admiten formatos habituales como PNG, JPG o GIF.
:::

## Dibujar gráficos de líneas ASCII

El subcomando `graph` dibuja gráficos de líneas ASCII a partir de los datos de entrada. Los datos suelen ser una columna de valores, por ejemplo la que genera el comando `seq`.

::::ul
::: li Gráfico de líneas ASCII sencillo

```bash
# Dibujar un gráfico de líneas ASCII sencillo
seq 1 10 | x ascii graph
```

:::
::::

## Renderizar diagramas Mermaid

El subcomando `mermaid` permite renderizar diagramas Mermaid en la terminal. Debes pasar el código Mermaid como entrada.

::: tip
El código Mermaid suele enviarse al comando por una tubería, por ejemplo:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## Simular fuegos artificiales en ASCII

El subcomando `firework` descarga y ejecuta `firework-rs` para simular fuegos artificiales en ASCII. Puedes elegir distintos efectos de demostración.

::::ul
::: li Demostración de fuegos artificiales 1

```bash
# Mostrar fuegos artificiales en ASCII con la demostración 1
x ascii firework -d 1
```

:::
::::

::: warning
Pulsa `esc` para salir del programa de fuegos artificiales
:::

## Resumen

El módulo `x ascii` ofrece un conjunto de herramientas que te ayudan a crear y procesar con facilidad todo tipo de piezas de arte ASCII. Desde consultar códigos ASCII hasta convertir imágenes y simular fuegos artificiales, el módulo pone a tu alcance interfaces de línea de comandos cómodas.

Visita [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) para saber más.
