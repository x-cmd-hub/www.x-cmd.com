---
url: /es/mod/fjo/repo.md
---
# x fjo repo

Gestión de repositorios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interfaz interactiva para mostrar repositorios por propietario |
| [x fjo repo ll](#x-fjo-repo-ll) | Interfaz interactiva para mostrar repositorios por propietario |
| [x fjo repo info](#x-fjo-repo-info) | Mostrar información del repositorio |
| [x fjo repo cl](#x-fjo-repo-cl) | Clonar el repositorio |
| [x fjo repo create](#x-fjo-repo-create) | Crear repositorio |
| [x fjo repo edit](#x-fjo-repo-edit) | Editar la configuración del repositorio |
| [x fjo repo tag](#x-fjo-repo-tag) | Listar las etiquetas del repositorio |
| [x fjo repo team](#x-fjo-repo-team) | Gestión de equipos del repositorio |
| [x fjo repo rm](#x-fjo-repo-rm) | Eliminar el repositorio |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | Gestión de colaboradores del repositorio |
| [x fjo repo branch](#x-fjo-repo-branch) | Gestión de ramas del repositorio |
| [x fjo repo pr](#x-fjo-repo-pr) | Gestión de pull requests del repositorio |
| [x fjo repo hook](#x-fjo-repo-hook) | Gestión de webhooks del repositorio |
| [x fjo repo release](#x-fjo-repo-release) | Gestión de versiones del repositorio |


### x fjo repo ls

Interfaz interactiva para mostrar repositorios por propietario



`x fjo repo ls` es un comando combinado de múltiples comandos para usar cómodamente
* `x fjo user repo ls`
* `x fjo org repo ls`



Si necesita más opciones de control, por favor úselas


- **Ejemplos**:

Salida como lista de los repositorios del usuario actual

```sh
x fjo repo ls
```

Listar los repositorios de la organización mediante una interfaz interactiva

```sh
x fjo repo ls <org_path>
```

- **Uso**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interfaz interactiva para mostrar repositorios por propietario


- **Uso**:

```sh
x fjo repo ll
```

### x fjo repo info

Mostrar información del repositorio


- **Uso**:

```sh
x fjo repo info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x fjo repo cl

Clonar el repositorio


- **Uso**:

```sh
x fjo repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Crear repositorio



`x fjo repo create` es un comando combinado de múltiples comandos para usar cómodamente
* `x fjo user repo create`
* `x fjo org repo create`

Si necesita más opciones de control o usarlo en scripts, por favor úselas


- **Ejemplos**:

Crear un repositorio público llamado x-cmd

```sh
x fjo repo create --access public x-cmd
```

- **Uso**:

```sh
x fjo repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Editar la configuración del repositorio


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x fjo repo edit --access private user/x-cmd
```

Renombrar el repositorio "x-cmd" a "myrepo"

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Uso**:

```sh
x fjo repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


### x fjo repo tag

Listar las etiquetas del repositorio


- **Uso**:

```sh
x fjo repo tag
```

### x fjo repo team

Gestión de equipos del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | Listar los equipos del repositorio |
| [x fjo repo team add](#x-fjo-repo-team-add) | Añadir un equipo a un repositorio |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Eliminar un equipo de un repositorio |


### x fjo repo team ls

Listar los equipos del repositorio


- **Uso**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Añadir un equipo a un repositorio


- **Ejemplos**:

Añadir un equipo al repositorio &lt;repo&gt;

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Eliminar un equipo de un repositorio


- **Ejemplos**:

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Eliminar el repositorio


- **Uso**:

```sh
x fjo repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x fjo repo collaborator

Gestión de colaboradores del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interfaz interactiva para mostrar colaboradores del repositorio |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | La tabla de terminal muestra colaboradores del repositorio |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Añadir colaborador al repositorio |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Editar el rol del colaborador del repositorio |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Eliminar colaborador del repositorio |


### x fjo repo collaborator ls

Interfaz interactiva para mostrar colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con una interfaz interactiva

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Uso**:

```sh
x fjo repo collaborator|c ls [FLAGS]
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


### x fjo repo collaborator ll

La tabla de terminal muestra colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con tabla de terminal

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Uso**:

```sh
x fjo repo collaborator|c ll [FLAGS]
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


### x fjo repo collaborator add

Añadir colaborador al repositorio


- **Ejemplos**:

Añadir al colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. Y el permiso es push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |
| `#n` |  |


### x fjo repo collaborator edit

Editar el rol del colaborador del repositorio


- **Uso**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |


### x fjo repo collaborator rm

Eliminar colaborador del repositorio


- **Uso**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |
| `#n` |  |


### x fjo repo branch

Gestión de ramas del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interfaz interactiva para mostrar ramas del repositorio |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | La tabla de terminal muestra ramas del repositorio |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Mostrar la información detallada de la rama |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Crear rama del repositorio |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Configurar la rama predeterminada del repositorio |


### x fjo repo branch ls

Interfaz interactiva para mostrar ramas del repositorio


- **Ejemplos**:

Usando una interfaz interactiva, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

La tabla de terminal muestra ramas del repositorio


- **Ejemplos**:

Usando una tabla de terminal, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Mostrar la información detallada de la rama


- **Ejemplos**:

Listar los detalles de la rama main en el repositorio x-cmd/x-cmd

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x fjo repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x fjo repo branch create

Crear rama del repositorio


- **Uso**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Configurar la rama predeterminada del repositorio


- **Uso**:

```sh
x fjo repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x fjo repo pr

Gestión de pull requests del repositorio


- **Ejemplos**:

Listar los pull requests cuyo estado es abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Crear un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | Listar pull requests |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Crear pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Editar pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Mostrar información del pull request |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Fusionar pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Usar el navegador para abrir el pull request |


### x fjo repo pr ls

Listar pull requests


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Crear pull request


- **Ejemplos**:

Creó un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Editar pull request


- **Uso**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Mostrar información del pull request


- **Uso**:

```sh
x fjo repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x fjo repo pr merge

Fusionar pull request


- **Ejemplos**:

Fusionar con squash el pull request &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Usar el navegador para abrir el pull request


- **Uso**:

```sh
x fjo repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x fjo repo hook

Gestión de webhooks del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | Listar los webhooks del repositorio |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Crear un webhook para el repositorio |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Editar la configuración del webhook del repositorio |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Mostrar información detallada del webhook del repositorio |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Eliminar el webhook del repositorio |


### x fjo repo hook ls

Listar los webhooks del repositorio


- **Uso**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Crear un webhook para el repositorio


- **Uso**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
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


### x fjo repo hook edit

Editar la configuración del webhook del repositorio


- **Uso**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo hook info

Mostrar información detallada del webhook del repositorio


- **Uso**:

```sh
x fjo repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo hook rm

Eliminar el webhook del repositorio


- **Uso**:

```sh
x fjo repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo release

Gestión de versiones del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas de x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Crear una versión para la etiqueta v0.0.1 en el repositorio x-cmd/x-cmd

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | Listar las versiones publicadas del repositorio |
| [x fjo repo release create](#x-fjo-repo-release-create) | Crear una versión publicada del repositorio |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Eliminar una versión publicada del repositorio |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Actualizar la información de la versión publicada |
| [x fjo repo release info](#x-fjo-repo-release-info) | Mostrar la información detallada del repositorio |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Mostrar la última versión publicada |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | Gestión de los archivos adjuntos de las versiones publicadas del repositorio |


### x fjo repo release ls

Listar las versiones publicadas del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas de x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Crear una versión publicada del repositorio


- **Ejemplos**:

Crear una versión publicada para la etiqueta v0.0.1

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Crear en la rama main de x-cmd/x-cmd una versión publicada con nombre v1.1.0 y descripción '# v1.1.0'

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x fjo repo release create [FLAGS]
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


### x fjo repo release rm

Eliminar una versión publicada del repositorio


- **Ejemplos**:

Eliminar la versión publicada con ID &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x fjo repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x fjo repo release edit

Actualizar la información de la versión publicada


- **Ejemplos**:

Editar la versión publicada con ID &lt;release_id&gt; como versión preliminar

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x fjo repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x fjo repo release info

Mostrar la información detallada del repositorio


- **Ejemplos**:

Mostrar la información de la versión publicada con ID &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x fjo repo release info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x fjo repo release latest

Mostrar la última versión publicada


- **Ejemplos**:

Mostrar la última versión publicada de x-cmd/x-cmd

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

Gestión de los archivos adjuntos de las versiones publicadas del repositorio


- **Ejemplos**:

Listar todos los archivos adjuntos de la versión publicada con ID &lt;releaese_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Subir el archivo &lt;file_path&gt; como archivos adjuntos de la versión publicada &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Descargar todos los archivos adjuntos de la versión publicada con ID &lt;release_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | Listar los archivos adjuntos de las versiones publicadas del repositorio |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Obtener la información de un archivo adjunto de una versión publicada del repositorio |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Subir un archivo adjunto de una versión publicada del repositorio |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Editar la información del archivo adjunto de una versión publicada del repositorio |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Eliminar un archivo adjunto de una versión publicada del repositorio |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Descargar los archivos adjuntos especificados del repositorio |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Descargar todos los archivos adjuntos de la versión publicada especificada |


### x fjo repo release attachment ls

Listar los archivos adjuntos de las versiones publicadas del repositorio


- **Ejemplos**:

Listar todos los archivos adjuntos de la versión publicada con ID &lt;releaese_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Obtener la información de un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Mostrar la información del archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x fjo repo release attachment upload

Subir un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Subir el archivo &lt;file_path&gt; como archivos adjuntos de la versión publicada &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Uso**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo adjunto que se va a subir, stdin '-' |


### x fjo repo release attachment edit

Editar la información del archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Cambiar el nombre de los archivos adjuntos del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x fjo repo release attachment rm

Eliminar un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Eliminar el archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x fjo repo release attachment download

Descargar los archivos adjuntos especificados del repositorio


- **Ejemplos**:

Descargar el archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x fjo repo release attachment downloadall

Descargar todos los archivos adjuntos de la versión publicada especificada


- **Ejemplos**:

Descargar todos los archivos adjuntos de la versión publicada con ID &lt;release_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |
