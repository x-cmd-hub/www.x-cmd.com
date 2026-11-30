---
url: /es/mod/gt/repo-hook.md
---
# x gt repo hook

gestión de webhooks del repositorio

## Ejemplos

Configurar los webhooks de push predeterminados del repositorio &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Configurar solo los webhooks de incidencias del repositorio &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | Listar webhooks del repositorio |
| [x gt repo hook create](#x-gt-repo-hook-create) | Crear webhook del repositorio |
| [x gt repo hook info](#x-gt-repo-hook-info) | Mostrar información detallada del webhook del repositorio |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | Editar la configuración del webhook del repositorio |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | Eliminar el webhook del repositorio |
| [x gt repo hook test](#x-gt-repo-hook-test) | Probar la conexión con la URL del webhook del repositorio |


### x gt repo hook ls

Listar webhooks del repositorio


- **Uso**:

```sh
x gt repo hook ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo hook create

Crear webhook del repositorio


- **Ejemplos**:

Configurar los webhooks de push predeterminados del repositorio &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Configurar solo los webhooks de incidencias del repositorio &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Uso**:

```sh
x gt repo hook create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--url` &lt;url&gt; | URL HTTP remota |
| `--encryption_type` &lt;password,signkey&gt; | tipo de cifrado |
| `--password` &lt;password&gt; | Solicitar una URL con contraseña para evitar solicitudes maliciosas |
| `--no_push_events` | Desactivar el evento de push de código (por defecto es el evento de push de código) |
| `--tag_push_events` | Activar el evento de push de etiqueta |
| `--issues_events` | Activar el evento de creación/cierre de incidencias |
| `--note_events` | Activar el evento de comentario de código/incidencia |
| `--merge_requests_events` | Activar el evento de petición de fusión/fusión |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo hook info

Mostrar información detallada del webhook del repositorio


- **Uso**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks (obtener con `x gt repo hook ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo hook edit

Editar la configuración del webhook del repositorio


- **Uso**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks (obtener con `x gt repo hook ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--url` &lt;url&gt; | URL HTTP remota |
| `--encryption_type` &lt;password,signkey&gt; | tipo de cifrado |
| `--password` &lt;password&gt; | Solicitar una URL con contraseña para evitar solicitudes maliciosas |
| `--no_push_events` | Desactivar el evento de push de código (por defecto es el evento de push de código) |
| `--tag_push_events` | Activar el evento de push de etiqueta |
| `--issues_events` | Activar el evento de creación/cierre de incidencias |
| `--note_events` | Activar el evento de comentario de código/incidencia |
| `--merge_requests_events` | Activar el evento de petición de fusión/fusión |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo hook rm

Eliminar el webhook del repositorio


- **Uso**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks (obtener con `x gt repo hook ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--yes`, `-y` | Ignorar la confirmación de eliminación |


### x gt repo hook test

Probar la conexión con la URL del webhook del repositorio


- **Uso**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks (obtener con `x gt repo hook ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
