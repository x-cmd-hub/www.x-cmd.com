---
url: /es/mod/fjo/pr.md
---
# x fjo pr

Gestión de pull requests del repositorio

## Ejemplos

Listar las pull requests con estado abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Crea un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | Listar pull requests |
| [x fjo pr create](#x-fjo-pr-create) | Crear pull request |
| [x fjo pr edit](#x-fjo-pr-edit) | Editar pull request |
| [x fjo pr info](#x-fjo-pr-info) | Mostrar información del pull request |
| [x fjo pr merge](#x-fjo-pr-merge) | Fusionar pull request |
| [x fjo pr view](#x-fjo-pr-view) | Usar el navegador para abrir el pull request |


### x fjo pr ls

Listar pull requests


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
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


### x fjo pr create

Crear pull request


- **Ejemplos**:

Creó un pull request en el repositorio x-cmd/x-cmd con el título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x fjo pr create [FLAGS]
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


### x fjo pr edit

Editar pull request


- **Uso**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo pr info

Mostrar información del pull request


- **Uso**:

```sh
x fjo pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x fjo pr merge

Fusionar pull request


- **Ejemplos**:

Fusionar con squash el pull request &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo pr view

Usar el navegador para abrir el pull request


- **Uso**:

```sh
x fjo pr view <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |
