---
url: /es/mod/cb/repo.md
---
# x cb repo

Gestión de repositorios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | Interfaz interactiva para mostrar los repositorios del propietario |
| [x cb repo ll](#x-cb-repo-ll) | Tabla de terminal para mostrar los repositorios del propietario |
| [x cb repo info](#x-cb-repo-info) | Mostrar información del repositorio |
| [x cb repo cl](#x-cb-repo-cl) | Clonar repositorio |
| [x cb repo create](#x-cb-repo-create) | Crear repositorio |
| [x cb repo edit](#x-cb-repo-edit) | Editar la configuración del repositorio |
| [x cb repo tag](#x-cb-repo-tag) | Listar las etiquetas del repositorio |
| [x cb repo team](#x-cb-repo-team) | Gestión de equipos del repositorio |
| [x cb repo rm](#x-cb-repo-rm) | Eliminar repositorio |
| [x cb repo collaborator](#x-cb-repo-collaborator) | Gestión de colaboradores del repositorio |
| [x cb repo branch](#x-cb-repo-branch) | Gestión de ramas del repositorio |
| [x cb repo pr](#x-cb-repo-pr) | Gestión de pull requests del repositorio |
| [x cb repo hook](#x-cb-repo-hook) | Gestión de webhooks del repositorio |
| [x cb repo release](#x-cb-repo-release) | Gestión de versiones del repositorio |


### x cb repo ls

Interfaz interactiva para mostrar los repositorios del propietario



`x cb repo ls` es un azúcar sintáctico de comandos múltiples para uso cómodo
* `x cb user repo ls`
* `x cb org repo ls`



Si necesita más opciones de control, por favor use estos comandos


- **Ejemplos**:

Mostrar como lista los repositorios del usuario actual

```sh
x cb repo ls
```

Listar los repositorios de la organización con una interfaz interactiva

```sh
x cb repo ls <org_path>
```

- **Uso**:

```sh
x cb repo ls
```

### x cb repo ll

Tabla de terminal para mostrar los repositorios del propietario


- **Uso**:

```sh
x cb repo ll
```

### x cb repo info

Mostrar información del repositorio


- **Uso**:

```sh
x cb repo info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x cb repo cl

Clonar repositorio


- **Uso**:

```sh
x cb repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;propietario&gt;/&lt;repositorio&gt; |


### x cb repo create

Crear repositorio



`x cb repo create` es un azúcar sintáctico de comandos múltiples para uso cómodo
* `x cb user repo create`
* `x cb org repo create`

Si necesita más opciones de control o usarlo en scripts, por favor use estos comandos


- **Ejemplos**:

Crear un repositorio público llamado x-cmd

```sh
x cb repo create --access public x-cmd
```

- **Uso**:

```sh
x cb repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

Editar la configuración del repositorio


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x cb repo edit --access private user/x-cmd
```

Renombrar el repositorio "x-cmd" a "myrepo"

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **Uso**:

```sh
x cb repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


### x cb repo tag

Listar las etiquetas del repositorio


- **Uso**:

```sh
x cb repo tag
```

### x cb repo team

Gestión de equipos del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | Listar los equipos del repositorio |
| [x cb repo team add](#x-cb-repo-team-add) | Añadir un equipo al repositorio |
| [x cb repo team rm](#x-cb-repo-team-rm) | Eliminar un equipo del repositorio |


### x cb repo team ls

Listar los equipos del repositorio


- **Uso**:

```sh
x cb repo team ls
```

### x cb repo team add

Añadir un equipo al repositorio


- **Ejemplos**:

Añadir un equipo al repositorio &lt;repo&gt;

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x cb repo team add
```

### x cb repo team rm

Eliminar un equipo del repositorio


- **Ejemplos**:

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x cb repo team rm
```

### x cb repo rm

Eliminar repositorio


- **Uso**:

```sh
x cb repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt; |


### x cb repo collaborator

Gestión de colaboradores del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | Interfaz interactiva para mostrar los colaboradores del repositorio |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | Tabla de terminal para mostrar los colaboradores del repositorio |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | Añadir colaborador al repositorio |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | Editar el rol del colaborador del repositorio |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | Eliminar colaborador del repositorio |


### x cb repo collaborator ls

Interfaz interactiva para mostrar los colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con una interfaz interactiva

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **Uso**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

Tabla de terminal para mostrar los colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt; con una tabla de terminal

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **Uso**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

Añadir colaborador al repositorio


- **Ejemplos**:

Añadir al colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. Y el permiso es push

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` |  |


### x cb repo collaborator edit

Editar el rol del colaborador del repositorio


- **Uso**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x cb repo collaborator rm

Eliminar colaborador del repositorio


- **Uso**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` |  |


### x cb repo branch

Gestión de ramas del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | Interfaz interactiva para mostrar las ramas del repositorio |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | Tabla de terminal muestra las ramas del repositorio |
| [x cb repo branch info](#x-cb-repo-branch-info) | Mostrar la información detallada de la rama |
| [x cb repo branch create](#x-cb-repo-branch-create) | Crear rama del repositorio |
| [x cb repo branch default](#x-cb-repo-branch-default) | Configurar la rama predeterminada del repositorio |


### x cb repo branch ls

Interfaz interactiva para mostrar las ramas del repositorio


- **Ejemplos**:

Usando una interfaz interactiva, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

Tabla de terminal muestra las ramas del repositorio


- **Ejemplos**:

Usando una tabla de terminal, listar todas las ramas del repositorio x-cmd/x-cmd

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb repo branch ll
```

### x cb repo branch info

Mostrar la información detallada de la rama


- **Ejemplos**:

Listar los detalles de la rama main en el repositorio x-cmd/x-cmd

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x cb repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x cb repo branch create

Crear rama del repositorio


- **Uso**:

```sh
x cb repo branch create
```

### x cb repo branch default

Configurar la rama predeterminada del repositorio


- **Uso**:

```sh
x cb repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


### x cb repo pr

Gestión de pull requests del repositorio


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Creó un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | Listar pull requests |
| [x cb repo pr create](#x-cb-repo-pr-create) | Crear pull request |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | Editar pull request |
| [x cb repo pr info](#x-cb-repo-pr-info) | Mostrar información del pull request |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | Fusionar pull request |
| [x cb repo pr view](#x-cb-repo-pr-view) | Usar el navegador para abrir el pull request |


### x cb repo pr ls

Listar pull requests


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

Crear pull request


- **Ejemplos**:

Creó un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

Editar pull request


- **Uso**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

Mostrar información del pull request


- **Uso**:

```sh
x cb repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x cb repo pr merge

Fusionar pull request


- **Ejemplos**:

Fusionar con squash el pull request &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

Usar el navegador para abrir el pull request


- **Uso**:

```sh
x cb repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x cb repo hook

Gestión de webhooks del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | Listar los webhooks del repositorio |
| [x cb repo hook create](#x-cb-repo-hook-create) | Crear un webhook del repositorio |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | Editar la configuración del webhook del repositorio |
| [x cb repo hook info](#x-cb-repo-hook-info) | Mostrar la información detallada del webhook del repositorio |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | Eliminar el webhook del repositorio |


### x cb repo hook ls

Listar los webhooks del repositorio


- **Uso**:

```sh
x cb repo hook ls
```

### x cb repo hook create

Crear un webhook del repositorio


- **Uso**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

Editar la configuración del webhook del repositorio


- **Uso**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

Mostrar la información detallada del webhook del repositorio


- **Uso**:

```sh
x cb repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x cb repo hook rm

Eliminar el webhook del repositorio


- **Uso**:

```sh
x cb repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de webhooks |


### x cb repo release

Gestión de versiones del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas de x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

Crear una versión para la etiqueta v0.0.1 en el repositorio x-cmd/x-cmd

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | Listar las versiones publicadas del repositorio |
| [x cb repo release create](#x-cb-repo-release-create) | Crear una versión publicada del repositorio |
| [x cb repo release rm](#x-cb-repo-release-rm) | Eliminar una versión publicada del repositorio |
| [x cb repo release edit](#x-cb-repo-release-edit) | Actualizar la información de la versión publicada |
| [x cb repo release info](#x-cb-repo-release-info) | Mostrar la información detallada del repositorio |
| [x cb repo release latest](#x-cb-repo-release-latest) | Mostrar la última versión publicada |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | Gestión de los archivos adjuntos de las versiones publicadas del repositorio |


### x cb repo release ls

Listar las versiones publicadas del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas de x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb repo release ls
```

### x cb repo release create

Crear una versión publicada del repositorio


- **Ejemplos**:

Crear una versión publicada para la etiqueta v0.0.1

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Crear en la rama main de x-cmd/x-cmd una versión publicada con nombre v1.1.0 y descripción '# v1.1.0'

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

Eliminar una versión publicada del repositorio


- **Ejemplos**:

Eliminar la versión publicada con ID &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x cb repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x cb repo release edit

Actualizar la información de la versión publicada


- **Ejemplos**:

Editar la versión publicada con ID &lt;release_id&gt; como versión preliminar

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x cb repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x cb repo release info

Mostrar la información detallada del repositorio


- **Ejemplos**:

Mostrar la información de la versión publicada con ID &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x cb repo release info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |


### x cb repo release latest

Mostrar la última versión publicada


- **Ejemplos**:

Mostrar la última versión publicada de x-cmd/x-cmd

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb repo release latest
```

### x cb repo release attachment

Gestión de los archivos adjuntos de las versiones publicadas del repositorio


- **Ejemplos**:

Listar todos los archivos adjuntos de la versión publicada con ID &lt;releaese_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Subir el archivo &lt;file_path&gt; como archivos adjuntos de la versión publicada &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Descargar todos los archivos adjuntos de la versión publicada con ID &lt;release_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | Listar los archivos adjuntos de las versiones publicadas del repositorio |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | Obtener la información de un archivo adjunto de una versión publicada del repositorio |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | Subir un archivo adjunto de una versión publicada del repositorio |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | Editar la información del archivo adjunto de una versión publicada del repositorio |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | Eliminar un archivo adjunto de una versión publicada del repositorio |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | Descargar los archivos adjuntos especificados del repositorio |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | Descargar todos los archivos adjuntos de la versión publicada especificada |


### x cb repo release attachment ls

Listar los archivos adjuntos de las versiones publicadas del repositorio


- **Ejemplos**:

Listar todos los archivos adjuntos de la versión publicada con ID &lt;releaese_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

Obtener la información de un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Mostrar la información del archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x cb repo release attachment upload

Subir un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Subir el archivo &lt;file_path&gt; como archivos adjuntos de la versión publicada &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Uso**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo adjunto que se va a subir, stdin '-' |


### x cb repo release attachment edit

Editar la información del archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Cambiar el nombre de los archivos adjuntos del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x cb repo release attachment rm

Eliminar un archivo adjunto de una versión publicada del repositorio


- **Ejemplos**:

Eliminar el archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x cb repo release attachment download

Descargar los archivos adjuntos especificados del repositorio


- **Ejemplos**:

Descargar el archivo adjunto con ID &lt;attachment_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del archivo adjunto |


### x cb repo release attachment downloadall

Descargar todos los archivos adjuntos de la versión publicada especificada


- **Ejemplos**:

Descargar todos los archivos adjuntos de la versión publicada con ID &lt;release_id&gt; del repositorio &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Uso**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |
