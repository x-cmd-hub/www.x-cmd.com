---
url: /es/mod/hub/site.md
---
# x hub site

Sitio de IA — consultar plantillas de Skill, crear y gestionar páginas web generadas por IA


::: tip Hub Site Phase 2 usa un modelo Page→Entry (añadir incremental): plantilla (HTML/CSS) + datos (array de entradas) + imágenes.
Flujo de trabajo típico del agente de IA:
1. Ejecuta `x hub site skill ls` para obtener las plantillas de Skill disponibles
2. Ejecuta `x hub site skill info <skillId>` para obtener el prompt (content), el entrySchema y la URL del HTML de ejemplo
3. Genera una página HTML de un solo archivo (o un ZIP que contenga index.html) según el prompt del Skill
4. (Opcional) Construye un JSON templateSchema según pageSchema y pásalo con `--data`
5. Ejecuta `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` para crear la Page
6. Lee la URL de compartir de la salida y muéstrasela al usuario
7. Añade contenido más adelante con `x hub site entry add`; sube imágenes con `x hub site media upload`; reemplaza plantillas con `x hub site template update`



Notas:
- Máximo 5MB por archivo de plantilla/imagen; 256KB por JSON de entrada; 50MB por paquete ZIP para compartir
- Límites de frecuencia: 10/min create page, 20/min operaciones de entrada o medios, 5/min reemplazo de plantilla
- Los campos de sistema de la entrada (entryId/createdAt/updatedAt) los genera el servidor; si se envían se ignoran
- Los nombres de archivo de plantilla deben ser planos; `/`, `\`, `..` están prohibidos
:::

::: tip Requisitos del archivo ZIP: si subes un ZIP, debe contener index.html como página de entrada.
Los archivos HTML individuales se pueden subir directamente sin comprimir.
:::

::: tip El parámetro `--data` en `site create` y `site template update` sirve como templateSchema
(una cadena JSON) para los metadatos de la plantilla de página; es opcional. Los campos de la entrada

se proporcionan mediante `site entry add --field key=value` y deben ajustarse al entrySchema del Skill.
:::


## Ejemplos

Listar todas las plantillas de Skill disponibles

```sh
x hub site skill ls
```

Ver detalles del Skill &lt;skillId&gt; (incluyendo prompt y esquema)

```sh
x hub site skill info <skillId>
```

Crear un sitio (Page) usando una plantilla de Skill, subiendo un archivo HTML/ZIP

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Listar todos los sitios

```sh
x hub site ls
```

Ver detalles del sitio y número de entradas

```sh
x hub site info <siteId>
```

Añadir una entrada al sitio &lt;siteId&gt;

```sh
x hub site entry add <siteId> --field text=<hello>
```

Listar todas las entradas del sitio &lt;siteId&gt;

```sh
x hub site entry ls <siteId>
```

Subir una imagen al sitio y devolver una ruta relativa para usarla en las entradas

```sh
x hub site media upload <siteId> <image>
```

Reemplazar los archivos de plantilla del sitio (conservando todos los datos de las entradas)

```sh
x hub site template update <siteId> <file>
```

Eliminar el sitio &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Consulta las plantillas de Skill disponibles. Un Skill define el prompt de IA (content), el esquema de página (pageSchema)

y el esquema de entradas (entrySchema) para un tipo de página. Skills típicos incluyen diarios, currículums, portafolios, etc.

Debes elegir un Skill antes de crear una Page. |
| [x hub site create](#x-hub-site-create) | Crea una Page subiendo un archivo de plantilla HTML/ZIP generado por IA y generando un enlace para compartir.

Primero debes elegir una plantilla de Skill mediante `x hub site skill ls/info`.

Al tener éxito devuelve el ID de la Page y la URL de compartir. Tras crearla, añade datos con `site entry add`. |
| [x hub site ls](#x-hub-site-ls) | Listar todas las Pages del usuario actual, devolviendo ID, título, Skill, URL de compartir y última actualización |
| [x hub site info](#x-hub-site-info) | Ver los detalles del sitio, devolviendo:
- Información básica (ID, título, Skill, URL de compartir)
- templateSchema: configuración de la plantilla de página (solo se muestra si se definió al crear)
- entryCount: número total de entradas en la Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Eliminar un sitio. Eliminación lógica, el enlace de compartir se invalidará de inmediato. Esta acción no se puede deshacer. |
| [x hub site template](#x-hub-site-template) | Gestionar los archivos de plantilla de una Page (HTML/CSS, etc.). Reemplazar la plantilla no afecta a las entradas existentes. |
| [x hub site entry](#x-hub-site-entry) | Gestionar las entradas de una Page (registros de datos incrementales). Cada entrada sigue el entrySchema del Skill,

con campos centrales del skill (p. ej. text, mood, images) y campos personalizados; los campos de sistema entryId/createdAt/updatedAt los genera el servidor. |
| [x hub site media](#x-hub-site-media) | Gestionar los recursos de imagen de una Page. Las imágenes subidas devuelven una ruta relativa para referenciarlas en los campos images de las entradas o en las plantillas.

Solo se permiten jpeg/png/gif/webp (SVG está bloqueado por riesgo de XSS). |


### x hub site skill

Consulta las plantillas de Skill disponibles. Un Skill define el prompt de IA (content), el esquema de página (pageSchema)

y el esquema de entradas (entrySchema) para un tipo de página. Skills típicos incluyen diarios, currículums, portafolios, etc.

Debes elegir un Skill antes de crear una Page.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | Listar todas las plantillas de Skill disponibles, devolviendo ID, nombre, descripción y categoría |
| [x hub site skill info](#x-hub-site-skill-info) | Ver los detalles del Skill, devolviendo:
- content: prompt de IA que guía la generación de la página
- schema: incluye pageSchema (configuración de página) y entrySchema (restricciones de campos de entrada con required, systemFields, properties)
- exampleHtmlUrl: URL del HTML de ejemplo como referencia de estilo |


### x hub site skill ls

Listar todas las plantillas de Skill disponibles, devolviendo ID, nombre, descripción y categoría


- **Ejemplos**:

Listar todas las plantillas de Skill disponibles

```sh
x hub site skill ls
```

Listar todas las plantillas de Skill en formato JSON

```sh
x hub site skill ls --json
```

- **Uso**:

```sh
x hub site skill ls
```

### x hub site skill info

Ver los detalles del Skill, devolviendo:
- content: prompt de IA que guía la generación de la página
- schema: incluye pageSchema (configuración de página) y entrySchema (restricciones de campos de entrada con required, systemFields, properties)
- exampleHtmlUrl: URL del HTML de ejemplo como referencia de estilo


- **Ejemplos**:

Ver detalles del Skill &lt;skillId&gt; (incluyendo el prompt de IA y el esquema)

```sh
x hub site skill info <skillId>
```

- **Uso**:

```sh
x hub site skill info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del Skill (de skill ls) |


### x hub site create

Crea una Page subiendo un archivo de plantilla HTML/ZIP generado por IA y generando un enlace para compartir.

Primero debes elegir una plantilla de Skill mediante `x hub site skill ls/info`.

Al tener éxito devuelve el ID de la Page y la URL de compartir. Tras crearla, añade datos con `site entry add`.


- **Ejemplos**:

Crear una Page usando una plantilla de Skill, subiendo un archivo de plantilla

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Crear una Page con un templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Uso**:

```sh
x hub site create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta local del archivo HTML o ZIP. Sube el HTML directamente o empaqueta varios archivos en ZIP (debe incluir index.html). Máximo 5MB. |


### x hub site ls

Listar todas las Pages del usuario actual, devolviendo ID, título, Skill, URL de compartir y última actualización


- **Ejemplos**:

Listar todos los sitios

```sh
x hub site ls
```

Listar todos los sitios en formato JSON

```sh
x hub site ls --json
```

- **Uso**:

```sh
x hub site ls|list
```

### x hub site info

Ver los detalles del sitio, devolviendo:
- Información básica (ID, título, Skill, URL de compartir)
- templateSchema: configuración de la plantilla de página (solo se muestra si se definió al crear)
- entryCount: número total de entradas en la Page
- createdAt / updatedAt


- **Ejemplos**:

Ver detalles del sitio y número de entradas

```sh
x hub site info <siteId>
```

- **Uso**:

```sh
x hub site info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio (de `x hub site ls`) |


### x hub site rm

Eliminar un sitio. Eliminación lógica, el enlace de compartir se invalidará de inmediato. Esta acción no se puede deshacer.


- **Ejemplos**:

Eliminar el sitio &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Uso**:

```sh
x hub site rm|delete <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |


### x hub site template

Gestionar los archivos de plantilla de una Page (HTML/CSS, etc.). Reemplazar la plantilla no afecta a las entradas existentes.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Reemplazar los archivos de plantilla de una Page (conservando todos los datos de las entradas). Se puede incluir un templateSchema actualizado.

El nombre del campo FormData es el nombre del archivo de plantilla (index.html, style.css, etc.); los separadores de ruta están prohibidos. |


### x hub site template update

Reemplazar los archivos de plantilla de una Page (conservando todos los datos de las entradas). Se puede incluir un templateSchema actualizado.

El nombre del campo FormData es el nombre del archivo de plantilla (index.html, style.css, etc.); los separadores de ruta están prohibidos.


- **Ejemplos**:

Reemplazar la plantilla del sitio, conservando las entradas

```sh
x hub site template update <siteId> <file>
```

Reemplazar la plantilla y actualizar templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Uso**:

```sh
x hub site template update <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |
| `#2` | Ruta del nuevo archivo de plantilla HTML/ZIP (se requiere index.html). Máximo 5MB. |


### x hub site entry

Gestionar las entradas de una Page (registros de datos incrementales). Cada entrada sigue el entrySchema del Skill,

con campos centrales del skill (p. ej. text, mood, images) y campos personalizados; los campos de sistema entryId/createdAt/updatedAt los genera el servidor.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Añadir una entrada a una Page. Pasa los campos con `--field key=value` (repetible);

los campos deben ajustarse al entrySchema del Skill. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Listar todas las entradas de una Page (las más recientes primero por createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Actualizar parcialmente una entrada (se combina con la original). Los campos de sistema (entryId/createdAt) no se pueden sobrescribir; updatedAt se actualiza. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Eliminar una entrada |


### x hub site entry add

Añadir una entrada a una Page. Pasa los campos con `--field key=value` (repetible);

los campos deben ajustarse al entrySchema del Skill.


- **Ejemplos**:

Añadir una entrada con text=hello

```sh
x hub site entry add <siteId> --field text=hello
```

Añadir una entrada con varios campos

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Uso**:

```sh
x hub site entry add|create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |


### x hub site entry ls

Listar todas las entradas de una Page (las más recientes primero por createdAt)


- **Ejemplos**:

Listar todas las entradas del sitio

```sh
x hub site entry ls <siteId>
```

Listar entradas en formato JSON

```sh
x hub site entry ls --json <siteId>
```

- **Uso**:

```sh
x hub site entry ls|list <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |


### x hub site entry update

Actualizar parcialmente una entrada (se combina con la original). Los campos de sistema (entryId/createdAt) no se pueden sobrescribir; updatedAt se actualiza.


- **Ejemplos**:

Actualizar el campo mood de la entrada especificada

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Uso**:

```sh
x hub site entry update <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |
| `#2` | ID de la entrada |


### x hub site entry rm

Eliminar una entrada


- **Ejemplos**:

Eliminar la entrada especificada

```sh
x hub site entry rm <siteId> <entryId>
```

- **Uso**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |
| `#2` | ID de la entrada |


### x hub site media

Gestionar los recursos de imagen de una Page. Las imágenes subidas devuelven una ruta relativa para referenciarlas en los campos images de las entradas o en las plantillas.

Solo se permiten jpeg/png/gif/webp (SVG está bloqueado por riesgo de XSS).


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Subir una imagen a la Page y devolver imageId y ruta relativa |


### x hub site media upload

Subir una imagen a la Page y devolver imageId y ruta relativa


- **Ejemplos**:

Subir una imagen y obtener la ruta relativa

```sh
x hub site media upload <siteId> <image>
```

- **Uso**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del sitio |
| `#2` | Ruta local del archivo de imagen (jpeg/png/gif/webp), máximo 5MB |
