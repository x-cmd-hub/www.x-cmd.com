---
url: /es/mod/emoji/cookbook-1.md
---
# x emoji - Tu asistente de emoji en la línea de comandos

¿Sigues sufriendo al escribir o buscar emojis concretos en la línea de comandos? ¿O quieres saber a qué categoría pertenece un emoji? ¡El comando `x emoji` es tu compañero de manos! No solo te deja explorar y buscar fácilmente una enorme cantidad de emojis, sino que además te permite usarlos cómodamente en scripts o documentos e incluso mantener tu biblioteca local de emoji sincronizada con los estándares de Unicode.

¡Vamos a ver rápidamente las funciones principales de `x emoji` con algunos ejemplos sencillos y prácticos!

::: tip Consejo
`x emoji` es una potente herramienta de línea de comandos que admite exploración interactiva, filtrado preciso, exportación de datos y actualizaciones automáticas.
:::

## Exploración interactiva: tu enciclopedia de emoji portátil

A veces solo quieres ver qué emojis interesantes hay disponibles, o encontrar uno a partir de una impresión general. En ese caso, la forma más simple y directa es iniciar la aplicación interactiva de `x emoji`.

Basta con que escribas esto en la terminal:

::::ul
::: li Ejecuta `x emoji`

```sh
x emoji
```

:::
::::

![emoji.1_1](/es/image/mod/emoji.1_1.webp)

:::: ul
::: li **Navegación con flechas**
Recorre la lista con ↑/↓.
:::
::: li **Panel de detalles**
Consulta el glifo, la descripción, el grupo y los metadatos relacionados.
:::
::: li **Búsqueda**
La mayoría de los selectores asignan `/` a la búsqueda, así que puedes saltar rápidamente.
:::
::::

Es como tener un diccionario de emoji siempre actualizado y a mano: muy intuitivo y cómodo.

## Búsqueda precisa: filtra por categoría y subcategoría

Si tienes un objetivo más concreto para el emoji que buscas, por ejemplo saber que pertenece a la categoría "smileys" dentro de la subcategoría "face-smiling", el comando `x emoji ls` te ayudará a localizarlo con precisión.

Supongamos que quieres encontrar todos los emojis de la categoría "smileys" (Smileys & Emotion) y la subcategoría "face-smiling" (Smiling Faces), puedes hacerlo así:

::::ul
::: li Lista por categoría y subcategoría

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/es/image/mod/emoji.1_2.webp)

Tras la ejecución, la terminal listará todos los emojis que cumplen estas dos condiciones. Esto es muy útil para encontrar deprisa una serie de emojis relacionados, por ejemplo cuando quieres usar un conjunto concreto de emojis de un tema en un artículo o en los comentarios de un script.

::: tip Consejo
Puedes ver todas las opciones de categoría y subcategoría disponibles con `x emoji ls --help`.
:::

## Exportación de datos: formato CSV para procesarlos mejor

`x emoji` no solo te deja ver emojis, sino que también exporta los resultados en distintos formatos para procesarlos después. CSV (Comma-Separated Values) es un formato de datos tabulares habitual, que se analiza con facilidad desde distintas hojas de cálculo o lenguajes de script.

Si queremos exportar los resultados del comando anterior (los emojis de la categoría `smileys` y la subcategoría `face-smiling`) en formato CSV, basta con añadir el parámetro `--csv`:

::::ul
::: li Exporta como CSV

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/es/image/mod/emoji.1_3.webp)

Cada fila representa un emoji e incluye la descripción, el propio carácter del emoji, el subgrupo, el grupo principal, el punto de código Unicode, el estado y la información de la versión de Unicode. Puedes importar estos datos en una hoja de cálculo o analizarlos y usarlos con scripts sin complicarte.

## Mantente al día: actualiza tu biblioteca de emoji

El mundo de los emoji también evoluciona sin parar. Los estándares Unicode publican emoji nuevos con regularidad. Para que tu comando `x emoji` use la lista de emoji más reciente, necesitas actualizar periódicamente el paquete local de recursos de emoji.

La operación de actualización es muy sencilla:

::::ul
::: li Actualiza los datos locales de emoji

```sh
x emoji update
```

:::
::::

Tras ejecutar este comando, `x emoji` descargará el archivo de datos de emoji más reciente desde fuentes oficiales o réplicas (como `unicode.org` o sus espejos). Se recomienda ejecutar este comando con regularidad para asegurarte de que puedes acceder a todos los emoji más recientes y molones.

::: warning Aviso
Actualizar la biblioteca de emoji con regularidad garantiza que usas los emoji más recientes, pero la primera descarga puede tardar algo según la velocidad de tu conexión.
:::

---

Con estos ejemplos `tldr` ya dominas el uso básico del comando `x emoji`. Ya sea que explores rápidamente, busques con precisión, exportes datos o te mantengas al día, `x emoji` ofrece a los usuarios de CLI una solución de emoji potente y cómoda. Ahora, prueba estos comandos en tu terminal y añade más diversión y color a tu experiencia en la línea de comandos.
