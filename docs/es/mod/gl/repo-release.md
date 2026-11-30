---
url: /es/mod/gl/repo-release.md
---
# x gl repo release

Gestión de versiones del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | Listar las versiones del repositorio |
| [x gl repo release create](#x-gl-repo-release-create) | Crear una versión del repositorio |
| [x gl repo release info](#x-gl-repo-release-info) | Mostrar información detallada del repositorio |
| [x gl repo release edit](#x-gl-repo-release-edit) | Editar la información de la versión |
| [x gl repo release rm](#x-gl-repo-release-rm) | Eliminar la versión del repositorio |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | Gestión de adjuntos de la versión |


### x gl repo release ls

Listar las versiones del repositorio


- **Uso**:

```sh
x gl repo release ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release create

Crear una versión del repositorio


- **Ejemplos**:

La etiqueta desde la que se crea la versión &lt;owner/repo&gt; v1.0.0

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Uso**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La etiqueta desde la que se crea la versión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--ref` | Puede ser un SHA de commit, otro nombre de etiqueta o un nombre de rama |
| `--name` &lt;relese_name&gt; | El nombre de la versión (por defecto, tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | La descripción de la versión |
| `--milestones` &lt;str&gt; | El título de cada hito con el que está asociada la versión |
| `--assets_links` &lt;JSON str (stdin -)&gt; | Un objeto json de enlaces de recursos preestablecidos. |
| `--released_at` &lt;ISO 8601&gt; | La fecha en la que la versión está/estuvo lista (por defecto, la hora actual) |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release info

Mostrar información detallada del repositorio


- **Uso**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La etiqueta Git con la que está asociada la versión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--include_html_description` | Si es verdadero, la respuesta incluye el Markdown de la descripción de la versión renderizado en HTML |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release edit

Editar la información de la versión


- **Uso**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La etiqueta Git con la que está asociada la versión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--name` | El nombre de la versión |
| `--description` | La descripción de la versión. Puedes usar Markdown |
| `--milestones` | El título de cada hito que se asociará a la versión |
| `--released_at` | La fecha en la que la versión está/estuvo lista |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release rm

Eliminar la versión del repositorio


- **Uso**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La etiqueta Git con la que está asociada la versión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |


### x gl repo release attachment

Gestión de adjuntos de la versión


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | Listar los enlaces de adjuntos de la versión del repositorio |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | Mostrar información detallada del adjunto de la versión |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | Crear un enlace de versión del repositorio |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | Editar la información del enlace de adjunto de la versión del repositorio |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | Eliminar el enlace de adjunto de la versión del repositorio |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | Subir un archivo como recurso y crear el enlace de recurso de la versión |


### x gl repo release attachment ls

Listar los enlaces de adjuntos de la versión del repositorio


- **Uso**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tag_name` | La etiqueta Git con la que está asociada la versión |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release attachment info

Mostrar información detallada del adjunto de la versión


- **Uso**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID del enlace |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tag_name` | La etiqueta Git con la que está asociada la versión |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release attachment create

Crear un enlace de versión del repositorio


- **Uso**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tag_name` | La etiqueta Git con la que está asociada la versión |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--name` | El nombre del enlace. Los nombres de enlace deben ser únicos en la versión |
| `--url` | La URL del enlace |
| `--filepath` | Ruta opcional para un enlace directo a un recurso |
| `--link_type` | El tipo del enlace |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release attachment edit

Editar la información del enlace de adjunto de la versión del repositorio


- **Uso**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID del enlace |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tag_name` | La etiqueta Git con la que está asociada la versión |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--name` | El nombre del enlace. Los nombres de enlace deben ser únicos en la versión |
| `--url` | La URL del enlace |
| `--filepath` | Ruta opcional para un enlace directo a un recurso |
| `--link_type` | El tipo del enlace |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo release attachment rm

Eliminar el enlace de adjunto de la versión del repositorio


- **Uso**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID del enlace |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--tag_name` | La etiqueta Git con la que está asociada la versión |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |


### x gl repo release attachment upload

Subir un archivo como recurso y crear el enlace de recurso de la versión


- **Ejemplos**:

Subir el archivo &lt;file_path&gt; como adjunto de la etiqueta de versión &lt;tag&gt; del repositorio &lt;owner/repo&gt;

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Uso**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de destino del archivo adjunto que se subirá (stdin -) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | La etiqueta Git con la que está asociada la versión |
| `--name` &lt;link_name&gt; | El nombre del enlace del adjunto (por defecto, el nombre del archivo) |
| `--filepath` &lt;path&gt; | Ruta opcional para un enlace directo a un recurso. (por defecto: /filename) |
| `--link_type` &lt;type&gt; | El tipo del enlace |
