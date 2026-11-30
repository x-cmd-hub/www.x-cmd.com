---
url: /es/mod/cht/cookbook-1.md
---

# x cht - Chuletas de línea de comandos para desarrolladores

## Introducción

El módulo `x cht` es una potente herramienta de línea de comandos que ayuda a los desarrolladores a consultar rápidamente chuletas de distintos comandos y lenguajes de programación. La fuente de datos del módulo es [cheat.sh](https://cht.sh/), una base de conocimiento mantenida por la comunidad que reúne numerosos lenguajes de programación, sistemas de bases de datos y comandos de Unix/Linux. `x cht` ofrece ejemplos concisos y claros para consultar sobre la marcha o buscar una función concreta, como una "chuleta" que llevas siempre contigo.

::: tip
Frente a una documentación de ayuda extensa, `x cht` ofrece ejemplos de uso más concisos y fáciles de entender, que te ayudan a dominar deprisa el uso de los comandos. Complementa a `x tldr` y a la documentación de ayuda tradicional:
- `x tldr`: Ofrece los ejemplos cortos más usados
- Documentación de ayuda: Ofrece explicaciones detalladas
- `x cht`: Cubre las distintas funciones y usos de los comandos
:::


## Funciones principales

`x cht` ofrece las siguientes funciones principales:

:::: ul

::: li **Consulta directa**
Ejecuta `x cht <command|language>` para obtener la chuleta de un comando o de un lenguaje; por ejemplo, `x cht ls`, `x cht python`.
:::

::: li **Búsqueda por palabra clave**
`x cht -s <keyword>` busca entre las chuletas con opciones de mayúsculas y minúsculas, recursión y límite de palabra; por ejemplo, `x cht -s python`, `x cht -s -r regex`.
:::

::: li **Tipos de chuleta especiales**
También tienes disponibles:

- `x cht :learn <language>` — introducciones al estilo `learn-x-in-minutes`
- `x cht :1line <language>` — colecciones de one-liners
- `x cht :weirdness <language>` — fragmentos raros o curiosos

:::

::::

## Ejemplos de uso

Aquí tienes algunos ejemplos de uso de `x cht`:

::::ul

::: li Obtener la chuleta del comando `ls`:

```bash
x cht ls
```
:::

::: li Obtener la chuleta del lenguaje Python:

```bash
x cht python
```
:::

::: li Buscar chuletas que contengan la palabra clave "regex" (sin distinguir mayúsculas, búsqueda recursiva):

```bash
x cht -s -i -r regex
```
:::

::: li Obtener una chuleta de Python pensada para principiantes:

```bash
x cht :learn python
```
:::

::: li Obtener la colección de one-liners de Python:

```bash
x cht :1line python
```
:::

::: li Listar todas las chuletas disponibles:

```bash
x cht -l
```
:::

::: li Ver la información de ayuda de `x cht`:

```bash
x cht -h  # o x cht --help o x cht :h
```
:::

::::


## Resumen

`x cht` es una herramienta de línea de comandos eficiente y cómoda que ayuda a los desarrolladores a consultar rápidamente chuletas de distintos comandos y lenguajes de programación, lo que mejora mucho la eficiencia del desarrollo. Con comandos concisos y una potente función de búsqueda, `x cht` se convierte en un asistente competente durante tu proceso de desarrollo. Recomendamos combinarla con `x tldr` y con la documentación de ayuda para obtener información más completa.
