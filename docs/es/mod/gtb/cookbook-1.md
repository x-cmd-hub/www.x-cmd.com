---
url: /es/mod/gtb/cookbook-1.md
---

# x gtb - Búsqueda y navegación de ebooks en Project Gutenberg

El módulo `x gtb` ofrece una interfaz de línea de comandos cómoda para buscar y explorar ebooks en Project Gutenberg. Project Gutenberg es una gran biblioteca digital con una enorme colección de libros de dominio público.

## Buscar libros

Puedes usar el comando `search` o `s` para buscar libros que coincidan con ciertos criterios.

```bash
x gtb search [keyword]
```

Por ejemplo, para buscar libros que contengan "Dumas":

```bash
x gtb search Dumas
```

Puedes usar el parámetro `--csv` para imprimir los resultados en formato CSV, o el parámetro `--app` para verlos en una interfaz interactiva:

```bash
x gtb search --csv Dumas  # Salida en formato CSV
x gtb search --app Dumas  # Vista en interfaz interactiva
```

## Ver los metadatos de un libro

El comando `meta` permite ver dónde se almacenan los datos de los libros y listar todos los libros:

```bash
x gtb meta
```

Puedes usar el subcomando `which` para ver dónde se almacenan los datos de los libros:

```bash
x gtb meta which
```

Del mismo modo, el subcomando `ls` lista todos los libros y admite los parámetros `--csv` y `--app`:

```bash
x gtb meta ls  # Listar todos los libros
x gtb meta ls --csv # Salida en formato CSV
x gtb meta ls --app # Vista en interfaz interactiva
```

## Buscar con DuckDuckGo

El comando `x gtb : [keyword]` usa DuckDuckGo para buscar información relacionada en el sitio de Project Gutenberg:

```bash
x gtb : dumas  # Buscar "dumas" en DuckDuckGo
```

## Obtener el texto de un libro

El comando `txt` permite obtener el contenido original de un libro concreto:

```bash
x gtb txt [book_id]
```

Por ejemplo, para obtener el texto del libro con ID 100:

```bash
x gtb txt 100
```

## Explorar libros de forma interactiva

El comando `show` te permite explorar el contenido de los libros de forma interactiva:

```bash
x gtb show [book_id]
```

Por ejemplo, para explorar interactivamente el libro con ID 100:

```bash
x gtb show 100
```

## Abrir un libro en el navegador

El comando `open` abre el libro en el navegador predeterminado y admite tres formatos: EPUB, texto y metadatos:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

Por ejemplo, para abrir la versión EPUB del libro con ID 100 en el navegador predeterminado:

```bash
x gtb open 100 --pub
```

## Inicio rápido

Aquí tienes algunos ejemplos de comandos `x gtb` de uso habitual:

::::ul
:::li `x gtb`
Listar todos los libros
:::

:::li `x gtb search Dumas`
Buscar libros que contengan "Dumas"
:::

:::li `x gtb : dumas`
Buscar "dumas" con DuckDuckGo
:::

:::li `x gtb show 100`
Obtener información detallada del libro con ID 100
:::
::::

::: tip
Para más usos de comandos, consulta la documentación oficial.
:::

Para más información, visita [https://x-cmd.com](https://x-cmd.com)
