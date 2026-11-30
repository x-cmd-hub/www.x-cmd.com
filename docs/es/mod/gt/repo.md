---
url: /es/mod/gt/repo.md
---
# x gt repo

Gestión de repositorios

## Ejemplos

Salida de los repositorios del usuario actual como lista

```sh
x gt repo ll
```

Interfaz interactiva para mostrar los repositorios del usuario actual

```sh
x gt repo ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | Interfaz interactiva para mostrar los repositorios por propietario |
| [x gt repo browse](#x-gt-repo-browse) | Abrir el repositorio en el navegador web |
| [x gt repo ll](#x-gt-repo-ll) | Listar repositorio |
| [x gt repo create](#x-gt-repo-create) | Crear repositorio |
| [x gt repo edit](#x-gt-repo-edit) | Editar la configuración del repositorio |
| [x gt repo rename](#x-gt-repo-rename) | Renombrar repositorio |
| [x gt repo info](#x-gt-repo-info) | Mostrar información detallada del repositorio |
| [x gt repo rm](#x-gt-repo-rm) | Eliminar repositorio |
| [x gt repo clear](#x-gt-repo-clear) | Vaciar repositorio |
| [x gt repo cl](#x-gt-repo-cl) | Clonar repositorio desde Gitee |
| [x gt repo fork](#x-gt-repo-fork) | Bifurcar repositorio desde Gitee |
| [x gt repo apply](#x-gt-repo-apply) | Gestionar el repositorio mediante configuración declarativa |
| [x gt repo collaborator](/es/mod/gt/repo-collaborator.md) | gestión de colaboradores del repositorio |
| [x gt repo pr](/es/mod/gt/repo-pr.md) | gestión de peticiones de fusión del repositorio |
| [x gt repo issue](/es/mod/gt/repo-issue.md) | gestión de incidencias del repositorio |
| [x gt repo tag](/es/mod/gt/repo-tag.md) | gestión de etiquetas del repositorio |
| [x gt repo push](/es/mod/gt/repo-push.md) | gestión de reglas de push del repositorio |
| [x gt repo hook](/es/mod/gt/repo-hook.md) | gestión de webhooks del repositorio |
| [x gt repo page](/es/mod/gt/repo-page.md) | gestión de páginas del repositorio |
| [x gt repo commit](/es/mod/gt/repo-commit.md) | gestión de commits del repositorio |
| [x gt repo branch](/es/mod/gt/repo-branch.md) | gestión de ramas del repositorio |
| [x gt repo release](/es/mod/gt/repo-release.md) | gestión de releases del repositorio |


### x gt repo ls

Interfaz interactiva para mostrar los repositorios por propietario



`x gt repo ls` es un azúcar de comandos múltiples para usar cómodamente
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



Si necesita más opciones de control, por favor úselas directamente


- **Ejemplos**:

Interfaz interactiva para mostrar los repositorios del usuario actual

```sh
x gt repo ls
```

Interfaz interactiva para mostrar los repositorios de &lt;org_path&gt;

```sh
x gt repo ls <org_path>
```

- **Uso**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath por defecto: usuario actual) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |


### x gt repo browse

Abrir el repositorio en el navegador web



::: tip Se puede especificar la variable de entorno `BROWSER` para usar un navegador al abrir
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Uso**:

```sh
x gt repo browse|b <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


### x gt repo ll

Listar repositorios por propietario



`x gt repo ls` es un azúcar de comandos múltiples para usar cómodamente
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

Si necesita más opciones de control o usarlo en un script, por favor úselas directamente


- **Ejemplos**:

Salida de los repositorios del usuario actual como lista

```sh
x gt repo ls
```

Salida de los repositorios de &lt;org_path&gt; como lista

```sh
x gt repo ls <org_path>
```

- **Uso**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (ownerPath por defecto: usuario actual) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo create

Crear repositorio



`x gt repo create` es un azúcar de comandos múltiples para usar cómodamente
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

Si necesita más opciones de control o usarlo en un script, por favor úselas directamente


- **Ejemplos**:

Crear un repositorio llamado &lt;repo_name&gt; para el usuario actual

```sh
x gt repo create <repo_name>
```

Crear un repositorio llamado &lt;repo_name&gt; para la organización &lt;org_path&gt;

```sh
x gt repo create <org_path>/<repo_name>
```

- **Uso**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--access` &lt;private,public&gt; | acceso al repositorio |
| `-p`, `--path` &lt;path&gt; | ruta del repositorio |
| `--description` &lt;desc&gt; | descripción del repositorio |
| `--homepage` &lt;url&gt; | página de inicio del repositorio |
| `--gitignore_template` &lt;template_name&gt; | plantilla de Git Ignore |
| `--license_template` &lt;license_name&gt; | plantilla de licencia |
| `--no_issue` | Prohibir incidencias en el repositorio |
| `--no_wiki` | Prohibir el wiki del repositorio |
| `--no_comment` | Prohibir comentarios en el repositorio |
| `--auto_init` | Inicializar el repositorio con README |


### x gt repo edit

Editar la configuración del repositorio


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x gt repo edit --access private user/x-cmd
```

Renombrar el repositorio "x-cmd" a "myrepo"

```sh
x gt repo edit --name myrepo user/x-cmd
```

Cambiar la rama por defecto del repositorio x-cmd a 'main' y deshabilitar la creación de incidencias

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Uso**:

```sh
x gt repo edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` &lt;rename&gt; | Renombrar repositorio |
| `--access` &lt;private,public&gt; | Acceso al repositorio |
| `-p`, `--path` &lt;path&gt; | Ruta del repositorio |
| `--description` &lt;desc&gt; | Descripción del repositorio |
| `--homepage` &lt;url&gt; | Página de inicio del repositorio |
| `--default_branch` &lt;branch_name&gt; | Rama predeterminada del repositorio |
| `--default_merge_method` &lt;way&gt; | Método de fusión predeterminado de PR del repositorio |
| `--no_issue` | Prohibir issues del repositorio |
| `--no_wiki` | Prohibir wiki del repositorio |
| `--no_comment` | Prohibir comentarios en el repositorio |
| `--no_security_hole` | Prohibir acceso público a issues del repositorio |
| `--no_pull_requests` | Prohibir pull requests del repositorio |
| `--no_online_edit` | Prohibir edición en línea del repositorio |
| `--no_lightweight_pr` | Prohibir lightweight pull requests del repositorio |
| `--yes`, `-y` | Ignorar la confirmación de acceso privado en la línea de comandos |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt repo rename

Renombrar repositorio


- **Uso**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Renombrar repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--yes`, `-y` | Ignorar la confirmación de renombrado |


### x gt repo info

Mostrar información detallada del repositorio


- **Uso**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo rm

Eliminar repositorio


- **Uso**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yes`, `-y` | Ignorar la confirmación de eliminación |


### x gt repo clear

Vaciar repositorio


- **Uso**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yes`, `-y` | Ignorar la confirmación de eliminación |


### x gt repo cl

Clonar repositorio desde Gitee


- **Uso**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `#2` | directorio |


### x gt repo fork

Bifurcar repositorio desde Gitee


- **Ejemplos**:

Bifurcar el repositorio &lt;owner/repo&gt; a los repositorios del usuario actual

```sh
x gt repo fork <owner/repo>
```

- **Uso**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Repositorio de destino &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Bifurcar en una organización |
| `-p`, `--path` &lt;path&gt; | ruta del repositorio tras el fork (por defecto, la ruta del repositorio de origen) |
| `--name` &lt;name&gt; | nombre del repositorio tras el fork (por defecto, el nombre del repositorio de origen) |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo apply

Gestionar el repositorio mediante configuración declarativa


- **Ejemplos**:

Usar repo.yml para gestionar el repositorio mediante configuración declarativa

```sh
x gt repo apply ./repo.yml
```

Usar repo.yml para gestionar el repositorio mediante configuración declarativa, y dar al usuario 'bot' de la configuración el alias 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Usar datos de configuración declarativa por stdin para gestionar el repositorio

```sh
cat ./repo.yml | x gt repo apply -
```

- **Uso**:

```sh
x gt repo apply <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo de declaración (yml, json), stdin '-' |
| `#n` | lista de nombres de alias |
