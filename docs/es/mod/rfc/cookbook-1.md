---
url: /es/mod/rfc/cookbook-1.md
---

# Consulta de RFC desde la línea de comandos con vista previa interactiva

## Vista previa interactiva de documentos RFC

Los **documentos RFC (Request for Comments)** son la colección autorizada de estándares y prácticas de Internet, y cubren todo tipo de protocolos de red, arquitecturas de sistema, buenas prácticas y mucho más. Con `x rfc` puedes hojear y consultar esos documentos rápidamente, sin descargarlos ni buscarlos a mano.

Basta con ejecutar el siguiente comando para abrir la APP interactiva y ver de un vistazo la información básica de un documento RFC:

```sh
x rfc
```

![x rfc](/es/image/mod/rfc.1_1.webp)

En la APP interactiva:

::::ul
:::li Tabla de la izquierda
Recorre los ID y los títulos de los documentos RFC para localizar rápido el documento que buscas
:::

:::li Ventana de vista previa de la derecha
Muestra la información clave del documento, como el autor, la fecha de publicación, las referencias RFC relacionadas, etc.
:::

:::li Siguientes pasos
Tras seleccionar un documento y pulsar Enter, puedes ver el contenido completo en modo de pantalla dividida
:::
::::

## Ver un documento RFC concreto

Si ya conoces el número del documento RFC, puedes ver directamente su contenido completo. Por ejemplo, para ver `RFC 1003`:

```sh
x rfc 1003
```

![x rfc 1003](/es/image/mod/rfc.1_2.webp)

Esto abre directamente el documento RFC 1003, de modo que puedes obtener rápido las especificaciones técnicas o descripciones de estándar relevantes.

## Búsqueda de documentos RFC en línea

Si no estás seguro del número exacto del documento RFC y quieres encontrar contenido sobre un tema concreto, puedes usar `x rfc :` para buscar en línea.

Este comando equivale a `x rfc ddgo` (atajo para la búsqueda en DuckDuckGo), que encuentra en el sitio web de los RFC los documentos que coinciden con el tema y muestra los resultados en una APP interactiva. Por ejemplo, para encontrar documentos RFC relacionados con CSV:

```sh
x rfc : csv
```

![x rfc : 1](/es/image/mod/rfc.1_3.webp)
![x rfc : 2](/es/image/mod/rfc.1_4.webp)

En la APP interactiva:

::::ul
:::li Tabla de la izquierda
Enumera los títulos de los resultados de búsqueda para captar rápido de qué tratan los documentos relacionados
:::

:::li Ventana de vista previa de la derecha
Muestra información detallada de los resultados, como la introducción, la URL, etc.
:::

:::li Siguientes pasos
Tras seleccionar un resultado de búsqueda y pulsar Enter, se ofrece un menú de accesos rápidos con los siguientes pasos, como exportar los resultados o abrir la URL correspondiente en el navegador
:::
::::

::: tip
Usa `x rfc :` para buscar RFC rápidamente, muy cómodo
:::

---
[Más] Para más información sobre el módulo rfc, visita el sitio web oficial de x-cmd: x-cmd.com/mod/rfc
