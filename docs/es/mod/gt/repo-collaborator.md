---
url: /es/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

gestión de colaboradores del repositorio

## Ejemplos

Listar los colaboradores del repositorio &lt;owner&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interfaz interactiva para mostrar los repositorios de los colaboradores |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | Listar colaboradores del repositorio |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Añadir colaborador al repositorio |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Editar el rol del colaborador del repositorio |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Eliminar colaborador del repositorio |


### x gt repo collaborator ls

Interfaz interactiva para mostrar los repositorios de los colaboradores


- **Ejemplos**:

Interfaz interactiva para mostrar los colaboradores del repositorio actual

```sh
x gt repo collaborator ls --repo <repo>
```

Interfaz interactiva para mostrar los colaboradores del repositorio de la organización &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Uso**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo collaborator ll

Listar colaboradores del repositorio


- **Ejemplos**:

Listar los colaboradores del repositorio del usuario actual

```sh
x gt repo collaborator ls --repo <repo>
```

Listar los colaboradores del repositorio de la organización &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Uso**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo collaborator add

Añadir colaborador al repositorio


- **Ejemplos**:

Añadir a &lt;user&gt; como colaborador de &lt;org&gt;/&lt;repo&gt;, con permiso push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--permission`, `-p` | permiso del colaborador |
| `--repo`, `-r` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo collaborator edit

Editar el rol del colaborador del repositorio



::: danger
Limitado por la interfaz de Gitee, los permisos personales no se pueden editar
:::


- **Ejemplos**:

Cambiar el permiso del colaborador &lt;user&gt; en &lt;org&gt;/&lt;repo&gt; a push

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | permiso del colaborador |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo collaborator rm

Eliminar colaborador del repositorio


- **Uso**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--yes`, `-y` | Ignorar la confirmación de eliminación |
