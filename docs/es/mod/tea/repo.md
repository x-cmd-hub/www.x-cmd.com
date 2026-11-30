---
url: /es/mod/tea/repo.md
---
# x tea repo

gestión de repositorios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interfaz interactiva para mostrar los repositorios por propietario |
| [x tea repo ll](#x-tea-repo-ll) | La tabla de terminal muestra los repositorios por propietario |
| [x tea repo info](#x-tea-repo-info) | Mostrar información del repositorio |
| [x tea repo cl](#x-tea-repo-cl) | Clonar el repositorio |
| [x tea repo create](#x-tea-repo-create) | Crear repositorio |
| [x tea repo edit](#x-tea-repo-edit) | Editar la configuración del repositorio |
| [x tea repo tag](#x-tea-repo-tag) | Listar las etiquetas del repositorio |
| [x tea repo team](#x-tea-repo-team) | Listar los equipos del repositorio |
| [x tea repo rm](#x-tea-repo-rm) | Eliminar el repositorio |
| [x tea repo collaborator](#x-tea-repo-collaborator) | Gestión de colaboradores del repositorio |
| [x tea repo branch](#x-tea-repo-branch) | Gestión de ramas del repositorio |
| [x tea repo pr](#x-tea-repo-pr) | Gestión de pull requests del repositorio |
| [x tea repo hook](#x-tea-repo-hook) | Gestión de webhooks del repositorio |
| [x tea repo release](#x-tea-repo-release) | Gestión de releases del repositorio |


### x tea repo ls

Interfaz interactiva para mostrar los repositorios por propietario



`x tea repo ls` es un azúcar sintáctico que combina varios comandos para usarlos cómodamente
* `x tea user repo ls`
* `x tea org repo ls`



Si necesita más opciones de control, por favor utilícelas directamente


- **Ejemplos**:

Salida en forma de lista de los repositorios del usuario actual

```sh
x tea repo ls
```

Listar los repositorios de la organización mediante una interfaz interactiva

```sh
x tea repo ls <org_path>
```

- **Uso**:

```sh
x tea repo ls
```

### x tea repo ll

La tabla de terminal muestra los repositorios por propietario


- **Uso**:

```sh
x tea repo ll
```

### x tea repo info

Mostrar información del repositorio


- **Uso**:

```sh
x tea repo info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x tea repo cl

Clonar el repositorio


- **Uso**:

```sh
x tea repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Crear repositorio



`x tea repo create` es un azúcar sintáctico que combina varios comandos para usarlos cómodamente
* `x tea user repo create`
* `x tea org repo create`

Si necesita más opciones de control o usarlo en scripts, por favor utilícelas directamente


- **Ejemplos**:

Crear un repositorio público llamado x-cmd

```sh
x tea repo create --access public x-cmd
```

- **Uso**:

```sh
x tea repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Editar la configuración del repositorio


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x tea repo edit --access private user/x-cmd
```

Renombrar el repositorio "x-cmd" a "myrepo"

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Uso**:

```sh
x tea repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


### x tea repo tag

Listar las etiquetas del repositorio


- **Uso**:

```sh
x tea repo tag
```

### x tea repo team

Listar los equipos del repositorio


- **Uso**:

```sh
x tea repo team
```

### x tea repo rm

Eliminar el repositorio


- **Uso**:

```sh
x tea repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x tea repo collaborator

Gestión de colaboradores del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | La interfaz interactiva muestra los colaboradores del repositorio |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | La tabla de terminal muestra los colaboradores del repositorio |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Añadir colaborador al repositorio |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Editar el rol del colaborador del repositorio |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Eliminar colaborador del repositorio |


### x tea repo collaborator ls

La interfaz interactiva muestra los colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con una interfaz interactiva

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Uso**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de datos por página |
| `--json`, `-j` | salida datos JSON en bruto |
| `--csv` | salida datos csv |
| `--yml` | salida datos yml |


### x tea repo collaborator ll

La tabla de terminal muestra los colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con una tabla de terminal

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Uso**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de datos por página |
| `--json`, `-j` | salida datos JSON en bruto |
| `--csv` | salida datos csv |
| `--yml` | salida datos yml |


### x tea repo collaborator add

Añadir colaborador al repositorio


- **Ejemplos**:

Añadir al colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. Y el permiso es push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` |  |


### x tea repo collaborator edit

Editar el rol del colaborador del repositorio


- **Uso**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x tea repo collaborator rm

Eliminar colaborador del repositorio


- **Uso**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` |  |


### x tea repo branch

Gestión de ramas del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | La interfaz interactiva muestra las ramas del repositorio |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | La tabla de terminal muestra las ramas del repositorio |
| [x tea repo branch info](#x-tea-repo-branch-info) | Mostrar la información detallada de la rama |
| [x tea repo branch create](#x-tea-repo-branch-create) | Crear rama del repositorio |
| [x tea repo branch default](#x-tea-repo-branch-default) | Configurar la rama predeterminada del repositorio |


### x tea repo branch ls

La interfaz interactiva muestra las ramas del repositorio


- **Ejemplos**:

Con una interfaz interactiva, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

La tabla de terminal muestra las ramas del repositorio


- **Ejemplos**:

Con una tabla de terminal, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Mostrar la información detallada de la rama


- **Ejemplos**:

Listar los detalles de la rama main en el repositorio x-cmd/x-cmd

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x tea repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x tea repo branch create

Crear rama del repositorio


- **Uso**:

```sh
x tea repo branch create
```

### x tea repo branch default

Configurar la rama predeterminada del repositorio


- **Uso**:

```sh
x tea repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x tea repo pr

Gestión de pull requests del repositorio


- **Ejemplos**:

Listar los pull requests cuyo estado es abierto

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Crear un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | Listar pull requests |
| [x tea repo pr create](#x-tea-repo-pr-create) | Crear pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Editar pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | Mostrar información del pull request |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Fusionar pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | Usar el navegador para abrir el pull request |


### x tea repo pr ls

Listar pull requests


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filtrar pull requests por estado |
| `--sort` &lt;way&gt; |  | Ordenar pull requests |
| `--labels` &lt;labels&gt; |  | etiquetas de la incidencia |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--milestone` &lt;id&gt; | número de hito |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de datos por página |
| `--json`, `-j` | emitir datos JSON en bruto |
| `--csv` | emitir datos csv |
| `--yml` | emitir datos yml |


### x tea repo pr create

Crear pull request


- **Ejemplos**:

Creó un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x tea repo pr create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |
| `--title` &lt;title&gt; | título del pull request |
| `--head` &lt;branch&gt; | rama de origen |
| `--base` &lt;branch&gt; | rama de destino |
| `--body` &lt;content&gt; | contenido del pull request |
| `--due_date` &lt;timestamp&gt; | fecha de vencimiento |
| `--assignee` &lt;assignee&gt; | Usuario responsable de este pull request |
| `--assignees` &lt;array&gt; | Usuario responsable de este pull request |
| `--milestone` &lt;id&gt; | número de hito |
| `--labels` &lt;labels&gt; | etiquetas |
| `--json`, `-j` | salida de datos JSON en bruto |


### x tea repo pr edit

Editar pull request


- **Uso**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado de la pull request |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--title` &lt;title&gt; | Título de la pull request |
| `--base` &lt;branch&gt; | rama de destino |
| `--body` &lt;content&gt; | contenido de la pull request |
| `--due_date` &lt;timestamp&gt; | fecha de vencimiento |
| `--unset_due_date` | quitar la fecha de vencimiento |
| `--assignee` &lt;assignee&gt; | usuario responsable de esta pull request |
| `--assignees` &lt;array&gt; | usuario responsable de esta pull request |
| `--milestone` &lt;id&gt; | número de hito |
| `--labels` &lt;labels&gt; | etiquetas |
| `--allow_maintainer_edit` | permitir la edición del mantenedor |
| `--json`, `-j` | salida de datos JSON en bruto |


### x tea repo pr info

Mostrar información del pull request


- **Uso**:

```sh
x tea repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x tea repo pr merge

Fusionar pull request


- **Ejemplos**:

Fusionar con squash el pull request &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | método de fusión |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--MergeCommitID` &lt;string&gt; | ID del commit de fusión |
| `--MergeMessageField` &lt;string&gt; | campo del mensaje de fusión |
| `--MergeTitleField` &lt;string&gt; | campo del título de fusión |
| `--head_commit_id` &lt;string&gt; | ID del commit principal |
| `--force_merge` | forzar la fusión |
| `--delete_branch_after_merge` | eliminar la rama tras la fusión |
| `--merge_when_checks_succeed` | fusionar cuando las comprobaciones tengan éxito |


### x tea repo pr view

Usar el navegador para abrir el pull request


- **Uso**:

```sh
x tea repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x tea repo hook

Gestión de webhooks del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | Enumerar los webhooks del repositorio |
| [x tea repo hook create](#x-tea-repo-hook-create) | Crear un webhook del repositorio |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Editar la configuración del webhook del repositorio |
| [x tea repo hook info](#x-tea-repo-hook-info) | Mostrar información detallada del webhook del repositorio |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Eliminar el webhook del repositorio |


### x tea repo hook ls

Enumerar los webhooks del repositorio


- **Uso**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Crear un webhook del repositorio


- **Uso**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | content_type de la petición |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |
| `--url` &lt;url&gt; | La URL a la que se entregarán las cargas útiles |
| `--type` &lt;type&gt; | tipos de webhook |
| `--events` &lt;events(separator ,)&gt; | eventos que activan el hook |
| `--branch_filter` &lt;string&gt; | filtro de ramas |
| `--authorization_header` &lt;string&gt; | cabecera de autorización |
| `--active` | Determina si se envían notificaciones cuando se activa el webhook |
| `--json`, `-j` | salida de datos JSON en bruto |


### x tea repo hook edit

Editar la configuración del webhook del repositorio


- **Uso**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Content_type de la solicitud |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--url` &lt;url&gt; | La URL a la que se entregarán las cargas útiles |
| `--events` &lt;events(separator ,)&gt; | eventos que desencadenan el hook |
| `--branch_filter` &lt;string&gt; | filtro de rama |
| `--authorization_header` &lt;string&gt; | cabecera de autorización |
| `--active` | Determina si se envían notificaciones cuando se activa el webhook |
| `--json`, `-j` | generar datos JSON sin procesar |


### x tea repo hook info

Mostrar información detallada del webhook del repositorio


- **Uso**:

```sh
x tea repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo hook rm

Eliminar el webhook del repositorio


- **Uso**:

```sh
x tea repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo release

Gestión de releases del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | Listar las versiones del repositorio |
| [x tea repo release create](#x-tea-repo-release-create) | Crear una versión del repositorio |
| [x tea repo release rm](#x-tea-repo-release-rm) | Eliminar una versión del repositorio |
| [x tea repo release edit](#x-tea-repo-release-edit) | Actualizar la información de la versión |
| [x tea repo release info](#x-tea-repo-release-info) | Mostrar información detallada del repositorio |
| [x tea repo release latest](#x-tea-repo-release-latest) | Mostrar la última versión |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | Gestión de adjuntos de versiones del repositorio |


### x tea repo release ls

Listar las versiones del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas de x-cmd

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo release ls
```

### x tea repo release create

Crear una versión del repositorio


- **Uso**:

```sh
x tea repo release create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_espacio&gt;/&lt;ruta_repositorio&gt; |
| `--tag` &lt;tag_name&gt; | Indique el nombre de la etiqueta |
| `--name` &lt;release_name&gt; | Nombre de la versión |
| `--body` &lt;release_desc&gt; | Descripción de la versión |
| `--target_commitish` &lt;target_commitish&gt; | Rama de la versión |
| `--draft` | Indica si es un borrador |
| `--prerelease` | Indica si es una versión preliminar |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x tea repo release rm

Eliminar una versión del repositorio


- **Uso**:

```sh
x tea repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x tea repo release edit

Actualizar la información de la versión


- **Uso**:

```sh
x tea repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x tea repo release info

Mostrar información detallada del repositorio


- **Uso**:

```sh
x tea repo release info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x tea repo release latest

Mostrar la última versión


- **Uso**:

```sh
x tea repo release latest
```

### x tea repo release attachment

Gestión de adjuntos de versiones del repositorio


- **Ejemplos**:

Listar los adjuntos de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | Listar los adjuntos de las versiones del repositorio |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Obtener información de un adjunto de una versión del repositorio |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Subir un adjunto de una versión del repositorio |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Editar la información de los adjuntos de las versiones del repositorio |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Eliminar un adjunto de una versión del repositorio |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Descargar los recursos adjuntos especificados del repositorio |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Descargar todos los recursos adjuntos de la versión especificada |


### x tea repo release attachment ls

Listar los adjuntos de las versiones del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Obtener información de un adjunto de una versión del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x tea repo release attachment upload

Subir un adjunto de una versión del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo adjunto que se va a subir, stdin '-' |


### x tea repo release attachment edit

Editar la información de los adjuntos de las versiones del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x tea repo release attachment rm

Eliminar un adjunto de una versión del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x tea repo release attachment download

Descargar los recursos adjuntos especificados del repositorio


- **Uso**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x tea repo release attachment downloadall

Descargar todos los recursos adjuntos de la versión especificada


- **Uso**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |
