---
url: /es/mod/gt/repo-pr.md
---
# x gt repo pr

gestión de peticiones de fusión del repositorio

## Ejemplos

Listar los PR en estado abierto de &lt;owner/repo&gt;

```sh
x gt repo pr ls --repo <owner/repo>
```

Aprobar la revisión, aprobar la prueba, fusionar en squash el PR &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | Configurar revisores y probadores del repositorio |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | Listar peticiones de fusión |
| [x gt repo pr create](#x-gt-repo-pr-create) | Crear petición de fusión |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | Editar petición de fusión |
| [x gt repo pr info](#x-gt-repo-pr-info) | Mostrar información de la petición de fusión |
| [x gt repo pr log](#x-gt-repo-pr-log) | Listar el registro de la petición de fusión |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | Listar los mensajes de commit de la petición de fusión |
| [x gt repo pr web](#x-gt-repo-pr-web) | Abrir la petición de fusión en el navegador |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | Fusionar petición de fusión |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | gestión de revisores de peticiones de fusión del repositorio |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | gestión de probadores de peticiones de fusión del repositorio |


### x gt repo pr set

Configurar revisores y probadores del repositorio


- **Ejemplos**:

Establecer x-foo y x-bar como revisores y probadores del repositorio &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Uso**:

```sh
x gt repo pr set [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los revisores |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los probadores |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de probadores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr ls

Listar peticiones de fusión


- **Uso**:

```sh
x gt repo pr ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--state` &lt;open,merged,closed,all&gt; | estado de la petición de fusión |
| `--head` &lt;branch&gt; | rama de origen |
| `--base` &lt;branch&gt; | rama de destino |
| `--since` &lt;ISO 8601&gt; | fecha de actualización desde |
| `--sort` &lt;created,updated...&gt; | forma de ordenación |
| `--direction` &lt;desc,asc&gt; | dirección de ordenación |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | filtrar por etiquetas |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr create

Crear petición de fusión


- **Uso**:

```sh
x gt repo pr create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--title` &lt;title&gt; | título de la petición de fusión |
| `--head` &lt;branch&gt; | rama de origen |
| `--base` &lt;branch&gt; | rama de destino |
| `--body` &lt;content&gt; | contenido de la petición de fusión |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | etiquetas |
| `--issue` &lt;issue_id&gt; | ID de la incidencia relacionada |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los revisores |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los probadores |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de probadores |
| `--close_related_issue` | cerrar la incidencia relacionada tras la fusión |
| `--prune_source_branch` | eliminar la rama de origen tras la fusión |
| `--draft` | establecer el PR como borrador |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr edit

Editar petición de fusión


- **Uso**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--state` &lt;open,closed&gt; | estado del PR |
| `--title` &lt;title&gt; | título de la petición de fusión |
| `--body` &lt;content&gt; | contenido de la petición de fusión |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | etiquetas |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de probadores |
| `--draft` | establecer el PR como borrador |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr info

Mostrar información de la petición de fusión


- **Uso**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr log

Listar el registro de la petición de fusión


- **Uso**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--sort` &lt;desc,asc...&gt; | forma de ordenación |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr commit

Listar los mensajes de commit de la petición de fusión


- **Uso**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo pr web

Abrir la petición de fusión en el navegador


- **Uso**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


### x gt repo pr merge

Fusionar petición de fusión


- **Uso**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | método de fusión |
| `--title` &lt;merge_title&gt; | título de la fusión |
| `--description` &lt;desc&gt; | descripción de la fusión |
| `--prune_source_branch` | eliminar la rama de origen |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr assign

gestión de revisores de peticiones de fusión del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | Añadir revisor |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | Eliminar revisor |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | Restablecer revisor |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | Gestionar la aprobación del revisor |


### x gt repo pr assign add

Añadir revisor


- **Uso**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los revisores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr assign rm

Eliminar revisor


- **Uso**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los revisores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr assign reset

Restablecer revisor


- **Uso**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--reset_all` | restablecer todos los revisores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr assign review

Gestionar la aprobación del revisor


- **Uso**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--force` | forzar |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr tester

gestión de probadores de peticiones de fusión del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | Añadir probador |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | Eliminar probador |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | Restablecer probador |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | Gestionar la aprobación de las pruebas |


### x gt repo pr tester add

Añadir probador


- **Uso**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los probadores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr tester rm

Eliminar probador


- **Uso**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nombres de usuario de los probadores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr tester reset

Restablecer probador


- **Uso**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--reset_all` | restablecer todos los probadores |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo pr tester test

Gestionar la aprobación de las pruebas


- **Uso**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--force` | forzar |
| `--json`, `-j` | salida de datos JSON en bruto |
