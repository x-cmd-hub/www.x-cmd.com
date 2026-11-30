---
url: /es/mod/gh/repo.md
---
# x gh repo

gestión de repositorios

## Ejemplos

Muestra como lista los repositorios del usuario actual

```sh
x gh repo ls
```

Interfaz interactiva muestra los repositorios del usuario actual

```sh
x gh repo app
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | Interfaz interactiva muestra los repositorios por propietario |
| [x gh repo ll](#x-gh-repo-ll) | Listar repositorios por propietario |
| [x gh repo info](#x-gh-repo-info) | Mostrar la información detallada del repositorio |
| [x gh repo create](#x-gh-repo-create) | Crear repositorio |
| [x gh repo edit](#x-gh-repo-edit) | Editar la configuración del repositorio |
| [x gh repo rename](#x-gh-repo-rename) | Renombrar repositorio |
| [x gh repo rm](#x-gh-repo-rm) | Eliminar repositorio |
| [x gh repo browse](#x-gh-repo-browse) | Abrir el repositorio en el navegador web |
| [x gh repo cl](#x-gh-repo-cl) | Clonar el repositorio desde GitHub |
| [x gh repo fork](#x-gh-repo-fork) | Bifurcar el repositorio desde GitHub |
| [x gh repo download](#x-gh-repo-download) | Descargar el archivo del repositorio desde GitHub |
| [x gh repo apply](#x-gh-repo-apply) | Gestionar el repositorio mediante configuración declarativa |
| [x gh repo team](#x-gh-repo-team) | Listar los equipos del repositorio |
| [x gh repo collaborator](/es/mod/gh/repo-collaborator.md) | gestión de colaboradores del repositorio |
| [x gh repo file](/es/mod/gh/repo-file.md) | gestión de colaboradores del repositorio |
| [x gh repo pr](/es/mod/gh/repo-pr.md) | gestión de pull requests del repositorio |
| [x gh repo hook](/es/mod/gh/repo-hook.md) | gestión de webhooks del repositorio |
| [x gh repo branch](/es/mod/gh/repo-branch.md) | gestión de ramas del repositorio |
| [x gh repo tag](/es/mod/gh/repo-tag.md) | gestión de etiquetas del repositorio |
| [x gh repo release](/es/mod/gh/repo-release.md) | gestión de versiones del repositorio |
| [x gh repo label](/es/mod/gh/repo-label.md) | gestión de etiquetas de incidencias del repositorio |
| [x gh repo topic](/es/mod/gh/repo-topic.md) | gestión de temas del repositorio |


### x gh repo ls

Interfaz interactiva muestra los repositorios por propietario



`x gh repo ls` es un comando combinado de múltiples comandos para usar convenientemente
* `x gh user repo ls`
* `x gh org repo ls`



Si necesita más opciones de control, por favor úselas


- **Ejemplos**:

Interfaz interactiva muestra los repositorios del usuario actual

```sh
x gh repo ls
```

Interfaz interactiva muestra los repositorios de &lt;org_path&gt;

```sh
x gh repo ls <org_path>
```

Listar todos los repositorios públicos actuales con interfaz interactiva

```sh
x gh repo ls --type public
```

Listar todos los repositorios públicos actuales ordenados por fecha de creación con interfaz interactiva

```sh
x gh repo ls --type public --sort created
```

- **Uso**:

```sh
x gh repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del propietario |


### x gh repo ll

Listar repositorios por propietario



`x gh repo ll` es un comando combinado de múltiples comandos para usar convenientemente
* `x gh user repo ll`
* `x gh org repo ll`

Si necesita más opciones de control o usarlo en scripts, por favor úselos


- **Ejemplos**:

Muestra como lista los repositorios del usuario actual

```sh
x gh repo ll
```

Muestra como lista los repositorios de &lt;org_path&gt;

```sh
x gh repo ll <org_path>
```

Listar todos los repositorios públicos actuales con tabla de terminal

```sh
x gh repo ll --type public
```

Listar todos los repositorios públicos actuales ordenados por fecha de creación con tabla de terminal

```sh
x gh repo ll --type public --sort created
```

- **Uso**:

```sh
x gh repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del propietario |


### x gh repo info

Mostrar la información detallada del repositorio


- **Ejemplos**:

Ver la información sobre el repositorio x-cmd

```sh
x gh repo info x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

Crear repositorio



`x gh repo create` es un comando combinado de múltiples comandos para usar convenientemente
* `x gh user repo create`
* `x gh org repo create`

Si necesita más opciones de control o usarlo en scripts, por favor úselos


- **Ejemplos**:

Crear un repositorio público llamado x-cmd

```sh
x gh repo create --access public x-cmd
```

Crear un repositorio de GitHub llamado "x-cmd" con licencia BSD-2-Clause y descripción "it is my repo"

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Uso**:

```sh
x gh repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

Editar la configuración del repositorio


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x gh repo edit --access private user/x-cmd
```

Renombrar el repositorio "x-cmd" a "myrepo"

```sh
x gh repo edit --name myrepo user/x-cmd
```

Cambiar la rama por defecto del repositorio x-cmd a 'main' y deshabilitar la creación de incidencias

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Uso**:

```sh
x gh repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | '&lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt;' |


### x gh repo rename

Renombrar repositorio


- **Ejemplos**:

renombrar el repositorio &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Uso**:

```sh
x gh repo rename <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Renombrado del repositorio |


### x gh repo rm

Eliminar repositorio


- **Ejemplos**:

Eliminar el repositorio &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo rm <owner>/<repo>
```

- **Uso**:

```sh
x gh repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

Abrir el repositorio en el navegador web


- **Uso**:

```sh
x gh repo browse|b <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

Clonar el repositorio desde GitHub


- **Uso**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | directorio |


### x gh repo fork

Bifurcar el repositorio desde GitHub


- **Ejemplos**:

Bifurcar el repositorio &lt;owner/repo&gt; a los repositorios del usuario actual

```sh
x gh repo fork <owner/repo>
```

- **Uso**:

```sh
x gh repo fork <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Repositorio de destino &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

Descargar el archivo del repositorio desde GitHub


- **Ejemplos**:

Descargar el archivo tarball de la rama por defecto del repositorio &lt;owner&gt;/&lt;repo&gt; en el directorio actual

```sh
x gh repo download <owner>/<repo>
```

Descargar el archivo zipball de la ref especificada &lt;commit SHA&#124;branch&#124;tag&gt; del repositorio &lt;owner&gt;/&lt;repo&gt; en el directorio actual

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

Descargar el repositorio &lt;owner&gt;/&lt;repo&gt; y descomprimir los archivos del archivo en la ruta de directorio &lt;dir&gt;

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Uso**:

```sh
x gh repo download <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (rama por defecto) o &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | ruta del archivo de archivo .tar.gz o .zip, o descomprimir el archivo en una ruta de directorio |


### x gh repo apply

Gestionar el repositorio mediante configuración declarativa


- **Ejemplos**:

Usar la configuración declarativa repo.yml para gestionar el repositorio

```sh
x gh repo apply ./repo.yml
```

Usar la configuración declarativa repo.yml para gestionar el repositorio y sustituir el nombre de alias del usuario 'bot' por 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

Usar los datos de configuración de la entrada estándar para gestionar el repositorio de forma declarativa

```sh
cat ./repo.yml | x gh repo apply -
```

- **Uso**:

```sh
x gh repo apply <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo de declaración (yml, json), stdin '-' |
| `#n` | lista de sustitución de alias |


### x gh repo team

Listar los equipos del repositorio


- **Uso**:

```sh
x gh repo team
```