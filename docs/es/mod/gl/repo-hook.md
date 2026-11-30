---
url: /es/mod/gl/repo-hook.md
---
# x gl repo hook

Gestión de hooks del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | Listar los hooks del repositorio |
| [x gl repo hook info](#x-gl-repo-hook-info) | Mostrar la información de los hooks del repositorio |
| [x gl repo hook create](#x-gl-repo-hook-create) | Crear un hook del repositorio |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | Editar un hook del repositorio |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | Eliminar un hook del repositorio |


### x gl repo hook ls

Listar los hooks del repositorio


- **Uso**:

```sh
x gl repo hook ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo hook info

Mostrar la información de los hooks del repositorio


- **Ejemplos**:

Obtener la información del hook con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El identificador único del hook |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo hook create

Crear un hook del repositorio


- **Ejemplos**:

Añadir un hook con la url &lt;url&gt; para el repositorio &lt;owner/repo&gt;

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Uso**:

```sh
x gl repo hook create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--url` | La URL del hook |
| `--token` | Token secreto para validar las cargas útiles recibidas |
| `--push_events_branch_filter` | Disparar el hook en eventos push solo para las ramas coincidentes |
| `--issues_events` | Disparar el hook en eventos de issues |
| `--job_events` | Disparar el hook en eventos de trabajos |
| `--note_events` | Disparar el hook en eventos de notas |
| `--push_events` | Disparar el hook en eventos push |
| `--pipeline_events` | Disparar el hook en eventos de pipeline |
| `--tag_push_events` | Disparar el hook en eventos push de etiquetas |
| `--wiki_page_events` | Disparar el hook en eventos del wiki |
| `--deployment_events` | Disparar el hook en eventos del wiki |
| `--merge_requests_events` | Disparar el hook en eventos del wiki |
| `--enable_ssl_verification` | Realizar la verificación SSL al disparar el hook |
| `--confidential_note_events` | Disparar el hook en eventos de notas confidenciales |
| `--confidential_issues_events` | Disparar el hook en eventos de issues confidenciales |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo hook edit

Editar un hook del repositorio


- **Ejemplos**:

Editar la url del hook con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Uso**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El identificador único del hook |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--url` | La URL del hook |
| `--token` | Token secreto para validar las cargas útiles recibidas |
| `--push_events_branch_filter` | Disparar el hook en eventos push solo para las ramas coincidentes |
| `--issues_events` | Disparar el hook en eventos de issues |
| `--job_events` | Disparar el hook en eventos de trabajos |
| `--note_events` | Disparar el hook en eventos de notas |
| `--push_events` | Disparar el hook en eventos push |
| `--pipeline_events` | Disparar el hook en eventos de pipeline |
| `--releases_events` | Disparar el hook en eventos de versión |
| `--tag_push_events` | Disparar el hook en eventos push de etiquetas |
| `--wiki_events` | Disparar el hook en eventos del wiki |
| `--deployment_events` | Disparar el hook en eventos del wiki |
| `--merge_requests_events` | Disparar el hook en eventos del wiki |
| `--enable_ssl_verification` | Realizar la verificación SSL al disparar el hook |
| `--confidential_note_events` | Disparar el hook en eventos de notas confidenciales |
| `--confidential_issues_events` | Disparar el hook en eventos de issues confidenciales |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo hook rm

Eliminar un hook del repositorio


- **Ejemplos**:

Eliminar la solicitud de fusión con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El identificador único del hook |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
