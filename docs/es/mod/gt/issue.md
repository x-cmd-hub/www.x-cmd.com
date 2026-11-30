---
url: /es/mod/gt/issue.md
---
# x gt issue

Gestión de incidencias

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | Listar issues |
| [x gt issue info](#x-gt-issue-info) | Obtener información del issue |
| [x gt issue create](#x-gt-issue-create) | Crear issue |
| [x gt issue edit](#x-gt-issue-edit) | Editar issue |


### x gt issue ls

Listar issues por propietario



`x gt issue ls` es un comando compuesto de múltiples comandos para usar cómodamente
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

Si necesita más opciones de control o usarlo en scripts, por favor úselos


- **Ejemplos**:

Listar los issues del usuario actual

```sh
x gt issue ls
```

Listar los issues del repositorio &lt;owner/repo&gt;

```sh
x gt issue ls <owner/repo>
```

Listar los issues de la empresa &lt;enterprise_address&gt;

```sh
x gt issue ls <enterprise_address>
```

- **Uso**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del propietario(enterprise&#124;owner/repo) [opcional: usar el usuario actual] |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | Dirección de orden |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado del issue |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Cantidad de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt issue info

Obtener información del issue



`x gt issue info` es un comando compuesto de múltiples comandos para usar cómodamente
* `x gt repo issue info`
* `x gt enterprise issue info`

Si necesita más opciones de control o usarlo en scripts, por favor úselos


- **Ejemplos**:

Obtener la información del issue &lt;issue_number&gt; del repositorio &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

Obtener la información del issue &lt;issue_number&gt; del repositorio &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

Obtener la información del issue &lt;issue_number&gt; de la empresa &lt;enterprise_address&gt;

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

Obtener la información del issue &lt;issue_number&gt; de la empresa &lt;enterprise_address&gt;

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Uso**:

```sh
x gt issue info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de issue(distingue mayúsculas y minúsculas, sin #) |


### x gt issue create

Crear issue


- **Uso**:

```sh
x gt issue create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--owner` &lt;path&gt; | Proporcionar el nombre del propietario (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | Título del issue |
| `--body` &lt;str&gt; | descripción del issue (soporta markdown) |
| `--type` &lt;issue_type&gt; | tipo de issue personalizado (el tipo predeterminado de la empresa es «Tarea») |
| `--assignee` &lt;user_login&gt; | responsable del issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | colaboradores del issue |
| `--milestone` &lt;id&gt; | ID de hito |
| `--labels` &lt;label(separator ,)&gt; | etiquetas del issue |
| `--program` &lt;id&gt; | ID de proyecto |
| `--security` | Marcar como issue privado |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt issue edit

Editar issue


- **Ejemplos**:

Cambiar el estado del issue &lt;issue_number&gt; de la empresa &lt;enterprise_address&gt; a en progreso

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Uso**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de issue(distingue mayúsculas y minúsculas, sin #) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--owner` &lt;path&gt; | Proporcionar el nombre del propietario (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | Estado del issue |
| `--title` &lt;title&gt; | Título del issue |
| `--body` &lt;str&gt; | descripción del issue (soporta markdown) |
| `--type` &lt;issue_type&gt; | tipo de issue personalizado (el tipo predeterminado de la empresa es «Tarea») |
| `--assignee` &lt;user_login&gt; | responsable del issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | colaboradores del issue |
| `--milestone` &lt;id&gt; | ID de hito |
| `--labels` &lt;label(separator ,)&gt; | etiquetas del issue |
| `--program` &lt;id&gt; | ID de proyecto |
| `--security` | Marcar como issue privado |
| `--json`, `-j` | Salida de datos JSON en bruto |
