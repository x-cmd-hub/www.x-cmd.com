---
url: /es/mod/cb/issue.md
---
# x cb issue

Gestión de incidencias del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | Listar issues del repositorio |
| [x cb issue create](#x-cb-issue-create) | Crear issue |
| [x cb issue edit](#x-cb-issue-edit) | Editar issue |
| [x cb issue close](#x-cb-issue-close) | Cerrar issue |
| [x cb issue reopen](#x-cb-issue-reopen) | Reabrir issue |


### x cb issue ls

Listar issues del repositorio


- **Ejemplos**:

Ver issues cerrados con la etiqueta "bug" en el repositorio x-cmd/x-cmd

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb issue ls
```

### x cb issue create

Crear issue


- **Ejemplos**:

Crear una issue en el repositorio ollama/ollama con el título "A new bug" y el contenido "it is a new bug"

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Uso**:

```sh
x cb issue create
```

### x cb issue edit

Editar issue


- **Uso**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb issue close

Cerrar issue


- **Ejemplos**:

Cerrar la issue con ID 20.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x cb issue close <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |


### x cb issue reopen

Reabrir issue


- **Ejemplos**:

Reabrir la issue con ID 20 en el repositorio x-cmd/x-cmd

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x cb issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |
