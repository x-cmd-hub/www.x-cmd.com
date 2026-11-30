---
url: /es/mod/mankier/cookbook-1.md
---

# x mankier - Herramienta de búsqueda y navegación de páginas de manual de ManKier

`x mankier` es una herramienta de línea de comandos para buscar y explorar páginas de manual en ManKier. ManKier ofrece una gran cantidad de páginas de manual de comandos Unix, y `x mankier` te permite acceder a esa información y usarla cómodamente.

## Explicar comandos

Usa el comando `explain` o `e` para explicar un comando de shell:

```bash
x mankier explain ls -l
```

Esto devuelve una explicación del comando `ls -l`.

## Buscar páginas de manual

Usa el comando `query` o `q` para buscar páginas de manual:

```bash
x mankier query grep
```

Esto busca todas las páginas de manual que contienen "grep". Puedes usar los parámetros `-j`, `-c` y `-y` para mostrar los resultados en formato JSON, CSV y YAML respectivamente. El parámetro `--app` muestra los resultados en una interfaz interactiva.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Obtener los detalles de una página de manual

Usa el comando `page` para obtener información detallada de una página de manual concreta:

```bash
x mankier page grep.1
```

Esto devuelve el contenido de la página de manual del comando `grep`. De forma similar, los parámetros `-j` y `-y` controlan el formato de salida.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Obtener el contenido de una sección de la página de manual

Usa el comando `section` para obtener el contenido de una sección concreta de una página de manual:

```bash
x mankier section grep.1 NAME
```

Esto devuelve el contenido de la sección "NAME" de la página de manual del comando `grep`. Los parámetros `--json` y `--txt` controlan el formato de salida.

## Obtener la información de referencias de una página de manual

Usa el comando `ref` para obtener todos los enlaces que apuntan a una página de manual concreta y los que salen de ella:

```bash
x mankier ref grep.1
```

Esto devuelve toda la información de enlaces relacionada con la página de manual `grep.1`. El parámetro `-j` controla el formato de salida.

## Buscar con DuckDuckGo

Usa el comando `ddgo` o `:` junto con DuckDuckGo para buscar información en el sitio de ManKier:

```bash
x mankier : awk
```

Esto usa DuckDuckGo para buscar en el sitio de ManKier información relacionada con "awk".

::: tip
ManKier ofrece una gran cantidad de páginas de manual de comandos Unix y es un recurso excelente para aprender comandos de Linux/Unix
:::

## Más información

Visita [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) para más información.
