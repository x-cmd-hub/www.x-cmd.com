---
url: /es/mod/se/cookbook-1.md
---

# x se - Buscador de Stack Exchange

El módulo `x se` es una potente herramienta de línea de comandos para buscar y navegar de forma eficiente por las preguntas y respuestas de la red de Stack Exchange. Admite varios métodos de búsqueda y ofrece distintos formatos de salida, así que encuentras rápido la información que necesitas.

## Configuración inicial (no hace falta configurar nada)

El módulo `x se` se puede usar directamente, sin ninguna configuración inicial.

## Buscar preguntas

Usa el comando `search` o `s` para buscar preguntas que coincidan con ciertos criterios.

```bash
x se search "how to use jq"
```

Este comando busca en la red de Stack Exchange las preguntas que contengan "how to use jq".

Puedes usar el parámetro `-j` o `--json` para la salida en formato JSON, el parámetro `-c` o `--csv` para la salida en formato CSV y el parámetro `--app` para ver los resultados en una interfaz interactiva.

```bash
x se search -j "how to use jq"  # Salida JSON
x se search -c "how to use jq"  # Salida CSV
x se search --app "how to use jq" # Interfaz interactiva
```

## Búsqueda por sitio

Puedes indicar en qué sitio de Stack Exchange buscar añadiendo la abreviatura del sitio detrás del comando de búsqueda. Por ejemplo, para buscar "how to use jq" en Ask Ubuntu:

```bash
x se :au search "how to use jq"
```

Para ver todas las abreviaturas de sitio admitidas, usa el comando `x se site ls`. También puedes usar `x se site domain <abbreviation>` para ver el nombre de dominio completo de una abreviatura.

## Obtener las respuestas de una pregunta

Usa el comando `question` o `q` para obtener las respuestas de una pregunta concreta. Necesitas indicar el ID de la pregunta.

```bash
x se question 75261408
```

Este comando obtiene la respuesta de la pregunta con ID 75261408. Del mismo modo, puedes usar los parámetros `-j`, `-c` y `--app` para controlar el formato de salida y la forma de visualizarla. El parámetro `--showall` muestra todas las respuestas de la pregunta, no solo la aceptada.

```bash
x se question --app 75261408 # Ver las respuestas de forma interactiva
x se question --showall 75261408 # Ver todas las respuestas
```

## Obtener una respuesta concreta

Usa el comando `answer` o `a` para obtener la información detallada de una respuesta concreta. Necesitas indicar el ID de la respuesta.

```bash
x se answer <answer_id>
```

## Buscar con DuckDuckGo

El comando `x se ddgo` te permite usar DuckDuckGo para buscar información en los sitios de Stack Exchange. Debes indicar la abreviatura del sitio y el contenido de la búsqueda.

```bash
x se ddgo :stackoverflow "how to use python"
```

Este comando usa DuckDuckGo para buscar "how to use python" en Stack Overflow.

::: tip
x se admite varios formatos de salida, entre ellos JSON, CSV y la interfaz interactiva
:::

## Resumen

El módulo `x se` ofrece una interfaz de línea de comandos simple y fácil de usar para buscar y navegar por la red de Stack Exchange de forma eficiente. Con opciones de búsqueda flexibles y varios formatos de salida, se adapta a las necesidades de distintos usuarios. Visita [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se) para saber más.
