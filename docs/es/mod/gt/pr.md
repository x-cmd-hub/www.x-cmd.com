---
url: /es/mod/gt/pr.md
---
# x gt pr

Gestión de pull requests

## Ejemplos

Listar los PR abiertos de &lt;owner/repo&gt;

```sh
x gt pr ls --repo <owner/repo>
```

Aprobar la revisión, aprobar las pruebas y fusionar por squash el PR &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Configurar revisores y testers del repositorio |
| [x gt pr ls](#x-gt-pr-ls) | Listar los pull request |
| [x gt pr create](#x-gt-pr-create) | Crear un pull request |
| [x gt pr edit](#x-gt-pr-edit) | Editar el pull request |
| [x gt pr info](#x-gt-pr-info) | Mostrar información del pull request |
| [x gt pr log](#x-gt-pr-log) | Listar el registro del pull request |
| [x gt pr commit](#x-gt-pr-commit) | Listar los mensajes de commit del pull request |
| [x gt pr browse](#x-gt-pr-browse) | Abrir el pull request en el navegador |
| [x gt pr merge](#x-gt-pr-merge) | Fusionar el pull request |
| [x gt pr assign](#x-gt-pr-assign) | Gestión de revisores de pull request del repositorio |
| [x gt pr tester](#x-gt-pr-tester) | Gestión de testers de pull request del repositorio |


### x gt pr set

Configurar revisores y testers del repositorio


- **Ejemplos**:

Establecer x-foo y x-bar como revisores y testers del repositorio &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Uso**:

```sh
x gt pr set [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nombres de usuario de revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nombres de usuario de testers |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testers |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt pr ls

Listar los pull request


- **Uso**:

```sh
x gt pr ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | Estado del PR |
| `--head` &lt;branch&gt; | Rama de origen |
| `--base` &lt;branch&gt; | Rama de destino |
| `--since` &lt;ISO 8601&gt; | Desde la fecha de actualización |
| `--sort` &lt;created,updated...&gt; | Método de ordenación |
| `--direction` &lt;desc,asc&gt; | Dirección de ordenación |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | Filtrar por etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV en bruto |
| `--yml` | Salida de datos YML en bruto |


### x gt pr create

Crear un pull request


- **Uso**:

```sh
x gt pr create [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | Título del pull request |
| `--head` &lt;branch&gt; | Rama de origen |
| `--base` &lt;branch&gt; | Rama de destino |
| `--body` &lt;content&gt; | Contenido del pull request |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | Etiquetas |
| `--issue` &lt;issue_id&gt; | ID del issue relacionado |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nombres de usuario de revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nombres de usuario de testers |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testers |
| `--close_related_issue` | Cerrar el issue relacionado tras la fusión |
| `--prune_source_branch` | Eliminar la rama de origen tras la fusión |
| `--draft` | Marcar el PR como borrador |
| `--squash` | Fusionar el PR usando squash |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt pr edit

Editar el pull request


- **Uso**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | Estado del pull request |
| `--title` &lt;title&gt; | Título del pull request |
| `--body` &lt;content&gt; | Contenido del pull request |
| `--milestone_number` &lt;id&gt; | ID de hito |
| `--labels` &lt;labels(separator ,)&gt; | Etiquetas |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testers |
| `--draft` | Marcar el PR como borrador |
| `--squash` | Fusionar el PR usando squash |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt pr info

Mostrar información del pull request


- **Uso**:

```sh
x gt pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr log

Listar el registro del pull request


- **Uso**:

```sh
x gt pr log <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr commit

Listar los mensajes de commit del pull request


- **Uso**:

```sh
x gt pr commit <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr browse

Abrir el pull request en el navegador


- **Uso**:

```sh
x gt pr browse|b <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr merge

Fusionar el pull request


- **Uso**:

```sh
x gt pr merge [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | Método de fusión |
| `--title` &lt;merge_title&gt; | Título de la fusión |
| `--description` &lt;desc&gt; | Descripción de la fusión |
| `--prune_source_branch` | Eliminar la rama de origen |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt pr assign

Gestión de revisores de pull request del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Añadir revisor |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Quitar revisor |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Restablecer revisores |
| [x gt pr assign review](#x-gt-pr-assign-review) | Gestionar la aprobación del revisor |


### x gt pr assign add

Añadir revisor


- **Uso**:

```sh
x gt pr assign add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr assign rm

Quitar revisor


- **Uso**:

```sh
x gt pr assign rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr assign reset

Restablecer revisores


- **Uso**:

```sh
x gt pr assign reset <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr assign review

Gestionar la aprobación del revisor


- **Uso**:

```sh
x gt pr assign review <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr tester

Gestión de testers de pull request del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Añadir tester |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Quitar tester |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Restablecer testers |
| [x gt pr tester test](#x-gt-pr-tester-test) | Gestionar la aprobación de las pruebas |


### x gt pr tester add

Añadir tester


- **Uso**:

```sh
x gt pr tester add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr tester rm

Quitar tester


- **Uso**:

```sh
x gt pr tester rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr tester reset

Restablecer testers


- **Uso**:

```sh
x gt pr tester reset <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gt pr tester test

Gestionar la aprobación de las pruebas


- **Uso**:

```sh
x gt pr tester test <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |
