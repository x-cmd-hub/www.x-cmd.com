---
url: /es/mod/tea/issue.md
---
# x tea issue

gestión de incidencias del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea issue ls](#x-tea-issue-ls) | Listar issues del repositorio |
| [x tea issue create](#x-tea-issue-create) | Crear issue |
| [x tea issue edit](#x-tea-issue-edit) | Editar issue |
| [x tea issue close](#x-tea-issue-close) | Cerrar issue |
| [x tea issue reopen](#x-tea-issue-reopen) | Reabrir issue |


### x tea issue ls

Listar issues del repositorio


- **Ejemplos**:

Ver issues cerrados con la etiqueta "bug" en el repositorio x-cmd/x-cmd

```sh
x tea issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea issue ls
```

### x tea issue create

Crear issue


- **Ejemplos**:

Crear un issue en el repositorio ollama/ollama con el título "A new bug" y el contenido "it is a new bug"

```sh
x tea issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Uso**:

```sh
x tea issue create
```

### x tea issue edit

Editar issue


- **Uso**:

```sh
x tea issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea issue close

Cerrar issue


- **Ejemplos**:

Cerrar el issue con ID 20.

```sh
x tea issue close -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x tea issue close <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |


### x tea issue reopen

Reabrir issue


- **Ejemplos**:

Reabrir el issue con ID 20 en el repositorio x-cmd/x-cmd

```sh
x tea issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x tea issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | el número que identifica el issue |
