---
url: /es/mod/gt/repo-issue.md
---
# x gt repo issue

gestión de incidencias del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | Listar incidencias del repositorio |
| [x gt repo issue info](#x-gt-repo-issue-info) | Obtener información detallada de la incidencia del repositorio |
| [x gt repo issue log](#x-gt-repo-issue-log) | Listar los registros de las incidencias del repositorio |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | gestión de comentarios de incidencias |


### x gt repo issue ls

Listar incidencias del repositorio


- **Uso**:

```sh
x gt repo issue ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--direction` &lt;desc,asc&gt; | dirección de ordenación |
| `--sort` &lt;created,updated&gt; | forma de ordenación |
| `--state` &lt;all,...&gt; | estado de la incidencia |
| `--labels` &lt;labels(separator ,)&gt; | filtrar por etiquetas |
| `--assignee` &lt;username&gt; | responsable |
| `--creator` &lt;username&gt; | creador |
| `--program` &lt;project_name&gt; | nombre del proyecto |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue info

Obtener información detallada de la incidencia del repositorio


- **Uso**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue log

Listar los registros de las incidencias del repositorio


- **Uso**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--sort` &lt;desc,asc&gt; | dirección de ordenación |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue comment

gestión de comentarios de incidencias


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | Listar todos los comentarios |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | Crear comentario |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | Editar comentario |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | Eliminar comentario |


### x gt repo issue comment ls

Listar todos los comentarios


- **Uso**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--since` &lt;ISO 8601&gt; | fecha desde |
| `--order` &lt;asc,desc&gt; | dirección de ordenación |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue comment create

Crear comentario


- **Uso**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--body` &lt;body&gt; | El contenido del comentario |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue comment edit

Editar comentario


- **Uso**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--body` &lt;body&gt; | El contenido del comentario |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo issue comment rm

Eliminar comentario


- **Uso**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de incidencia (distingue mayúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
