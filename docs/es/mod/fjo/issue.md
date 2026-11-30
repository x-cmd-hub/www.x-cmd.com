---
url: /es/mod/fjo/issue.md
---
# x fjo issue

Gestión de incidencias del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | Listar los issues del repositorio |
| [x fjo issue create](#x-fjo-issue-create) | Crear un issue |
| [x fjo issue edit](#x-fjo-issue-edit) | Editar un issue |
| [x fjo issue close](#x-fjo-issue-close) | Cerrar un issue |
| [x fjo issue reopen](#x-fjo-issue-reopen) | Reabrir un issue |


### x fjo issue ls

Listar los issues del repositorio


- **Ejemplos**:

Ver los issues cerrados con la etiqueta "bug" en el repositorio x-cmd/x-cmd

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo issue ls
```

### x fjo issue create

Crear un issue


- **Ejemplos**:

Crear un issue en el repositorio ollama/ollama con el título "A new bug" y el contenido "it is a new bug"

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Uso**:

```sh
x fjo issue create
```

### x fjo issue edit

Editar un issue


- **Uso**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El número que identifica la incidencia |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado de la incidencia |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--title` &lt;string&gt; | título de la incidencia |
| `--ref` &lt;base&gt; | nombre de la rama base o .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | El contenido de la incidencia |
| `--assignees` &lt;Array&gt; | Usuario responsable de esta solicitud de extracción |
| `--milestone` &lt;id&gt; | número de hito |
| `--due_date` &lt;timestamp&gt; | fecha de vencimiento |
| `--unset_due_date` | quitar la fecha de vencimiento |
| `--json`, `-j` | salida de datos JSON en bruto |


### x fjo issue close

Cerrar un issue


- **Ejemplos**:

Cerrar el issue con ID 20.

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x fjo issue close <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |


### x fjo issue reopen

Reabrir un issue


- **Ejemplos**:

Reabrir el issue con ID 20 en el repositorio x-cmd/x-cmd

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x fjo issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |
