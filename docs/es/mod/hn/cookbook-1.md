---
url: /es/mod/hn/cookbook-1.md
---

# x hn - Navegador de Hacker News desde la línea de comandos

El módulo `x hn` ofrece una potente interfaz de línea de comandos para explorar las noticias y la información del sitio Hacker News (HN). Te permite ver distintas publicaciones de HN en un formato de tabla interactivo, con funciones cómodas para abrir enlaces y ver los datos.

## Inicio rápido

Por defecto, `x hn` muestra las publicaciones principales de HN:

```bash
x hn
```

Puedes ver otros tipos de publicaciones con los siguientes comandos:

::::ul
:::li Publicaciones nuevas
`x hn new`
:::

:::li Mejores publicaciones
`x hn best`
:::

:::li Publicaciones de preguntas
`x hn ask`
:::

:::li Publicaciones de proyectos
`x hn show`
:::

:::li Publicaciones de empleo
`x hn job`
:::
::::

## Ver los detalles de una publicación

Usa el subcomando `item` para ver el contenido de una publicación concreta:

```bash
x hn item <item_id>
```

`<item_id>` es el número de ID de la publicación. Puedes personalizar el formato de salida con las siguientes opciones:

::::ul
:::li `--browse`
Abre la página de comentarios del artículo de HN
:::

:::li `--link`
Abre la página de enlace del artículo de HN (si existe)
:::

:::li `--reader`
Usa el jina reader para obtener información de la página de enlace del artículo de HN
:::

:::li `--preview`
Muestra el resultado en formato de vista previa
:::

:::li `--csv`
Muestra el resultado en formato CSV
:::

:::li `--json`
Muestra el resultado en formato JSON
:::
::::

Por ejemplo, para ver la página de comentarios de la publicación con ID 12345:

```bash
x hn item 12345 --browse
```

## Ver información de un usuario

Usa el subcomando `user` para ver información de un usuario de HN:

```bash
x hn user <user_id>
```

`<user_id>` es el número de ID del usuario. De forma similar, puedes usar las opciones `--app` (por defecto, formato legible por personas), `--csv` y `--json` para personalizar el formato de salida.

## Calcular el índice h de un usuario

Usa el subcomando `hi` o `hidx` para calcular el índice h de un usuario:

```bash
x hn hi <user_id>
```

`<user_id>` es el número de ID del usuario.

## Gestión de la configuración

`x hn` ofrece funciones flexibles de gestión de la configuración:

::::ul
:::li `init`
Inicializa la configuración en modo interactivo
:::

:::li `cfg`
Gestiona opciones de configuración como el tiempo de conservación de los datos, su ubicación y la información del proxy. Puedes usar `cfg set` para establecer la configuración y `cfg cat` para ver la configuración actual. `cfg clear` borra los ajustes de la sesión actual y restaura los valores por defecto
:::
::::

## Buscar con DuckDuckGo

`x hn` integra la funcionalidad de búsqueda de DuckDuckGo, así te resulta cómodo buscar información en el sitio Hacker News:

::::ul
:::li `x hn : <keyword>`
Usa DuckDuckGo para buscar información relacionada en el sitio Hacker News
:::

:::li `x hn :: <keyword>`
Usa DuckDuckGo y la IA para buscar información relacionada en Hacker News
:::
::::

## Otras funciones

* **Paginación:** `x hn` permite mostrar de forma paginada un gran número de publicaciones, lo que facilita la navegación.
* **Traducción:** Combinado con otras herramientas, como `@zh` (traducción al chino simplificado), puedes traducir cómodamente el contenido de las publicaciones de HN.
* **Rango de datos:** Puedes indicar el rango de publicaciones a mostrar, por ejemplo `x hn top 11,20` para ver las publicaciones principales de la 11 a la 20.

## Ejemplos

::::ul
:::li Ver las mejores publicaciones de HN en formato de vista previa
`x hn best --preview`
:::

:::li Ver las publicaciones principales de HN de la 11 a la 20 y generar la salida en formato JSON
`x hn top --json 11,20`
:::

:::li Buscar información sobre "nodejs" en Hacker News
`x hn : nodejs`
:::

:::li Buscar información sobre "llama3" en Hacker News, usando la IA para ayudar con los resultados
`x hn :: llama3`
:::

:::li Traducir el contenido en vista previa de las mejores publicaciones de HN (requiere instalar las herramientas de traducción correspondientes)
`x hn best --preview | @zh`
:::
::::

Espero que esta documentación te ayude a sacarle mejor partido al módulo `x hn`. Para más información, visita [https://x-cmd.com](https://x-cmd.com)
