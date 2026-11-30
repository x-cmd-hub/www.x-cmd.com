---
url: /es/mod/gh/org.md
---
# x gh org

gestión de organizaciones

## Ejemplos

Listar todas las organizaciones del usuario

```sh
x gh org ls
```

Añadir el miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

Listar todos los repositorios públicos de una organización con interfaz interactiva

```sh
x gh org repo ls --type public x-cmd
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

Ver los issues cerrados con la etiqueta "bug" en la organización x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | Listar todas las organizaciones |
| [x gh org info](#x-gh-org-info) | Mostrar información de la organización |
| [x gh org membership](#x-gh-org-membership) | gestión de membresías de la organización |
| [x gh org repo](#x-gh-org-repo) | gestión de repositorios de la organización |
| [x gh org issue](#x-gh-org-issue) | listar los issues de la organización |
| [x gh org apply](#x-gh-org-apply) | gestionar la organización mediante configuración declarativa |


### x gh org ls

Listar todas las organizaciones


- **Ejemplos**:

Listar todas las organizaciones del usuario

```sh
x gh org ls
```

Listar todas las organizaciones de &lt;user&gt;

```sh
x gh org ls --user <user>
```

- **Uso**:

```sh
x gh org ls
```

### x gh org info

Mostrar información de la organización


- **Ejemplos**:

Ver la información sobre la organización x-cmd

```sh
x gh org info x-cmd
```

- **Uso**:

```sh
x gh org info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x gh org membership

gestión de membresías de la organización


- **Ejemplos**:

Listar todos los miembros de la organización con una UI interactiva

```sh
x gh org membership ls --org x-cmd
```

Añadir al miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | Mostrar la membresía de la organización con una UI interactiva |
| [x gh org membership ll](#x-gh-org-membership-ll) | Listar los miembros de la organización |
| [x gh org membership add](#x-gh-org-membership-add) | Añadir un miembro a la organización |
| [x gh org membership edit](#x-gh-org-membership-edit) | Actualizar el rol de membresía de la organización |
| [x gh org membership info](#x-gh-org-membership-info) | Mostrar información de la membresía del equipo |
| [x gh org membership rm](#x-gh-org-membership-rm) | Eliminar la membresía de la organización |


### x gh org membership ls

Mostrar la membresía de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd con una UI interactiva

```sh
x gh org membership ls --org x-cmd
```

- **Uso**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

Listar los miembros de la organización


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd con una tabla de terminal

```sh
x gh org membership ll --org x-cmd
```

- **Uso**:

```sh
x gh org membership|member ll
```

### x gh org membership add

Añadir un miembro a la organización


- **Ejemplos**:

Añadir al miembro &lt;user&gt; a &lt;org&gt;

```sh
x gh org membership add --org <org> <user>
```

Añadir al miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Uso**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | ruta de inicio de sesión del usuario |
| `#1` | ruta de inicio de sesión del usuario |


### x gh org membership edit

Actualizar el rol de membresía de la organización


- **Ejemplos**:

Editar al miembro &lt;user&gt; de la organización &lt;org&gt; con privilegios de administrador

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Uso**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x gh org membership info

Mostrar información de la membresía del equipo


- **Ejemplos**:

Ver la información del miembro &lt;user&gt; en la organización &lt;org&gt;

```sh
x gh org membership info --org <org> <user>
```

- **Uso**:

```sh
x gh org membership|member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x gh org membership rm

Eliminar la membresía de la organización


- **Ejemplos**:

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Uso**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` | ruta de inicio de sesión del usuario |


### x gh org repo

gestión de repositorios de la organización


- **Ejemplos**:

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

cambiar el repositorio x-cmd a un repositorio privado

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | mostrar los repositorios de la organización con una UI interactiva |
| [x gh org repo ll](#x-gh-org-repo-ll) | listar los repositorios de la organización |
| [x gh org repo create](#x-gh-org-repo-create) | crear repositorio de la organización |
| [x gh org repo edit](#x-gh-org-repo-edit) | editar la configuración del repositorio de la organización |


### x gh org repo ls

mostrar los repositorios de la organización con una UI interactiva



::: tip `--type` devuelve el tipo de repositorios especificado:
* forks: Devuelve los repositorios de tipo fork
* sources: Devuelve los repositorios de código propios excepto los de tipo fork
* member: Devuelve los repositorios como miembro
:::


- **Ejemplos**:

listar todos los repositorios públicos de una organización con una UI interactiva

```sh
x gh org repo ls --type public x-cmd
```

- **Uso**:

```sh
x gh org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x gh org repo ll

listar los repositorios de la organización



::: tip `--type` devuelve el tipo de repositorios especificado:
* forks: Devuelve los repositorios de tipo fork
* sources: Devuelve los repositorios de código propios excepto los de tipo fork
* member: Devuelve los repositorios como miembro
:::


- **Ejemplos**:

listar todos los repositorios públicos de una organización con una tabla

```sh
x gh org repo ll --type public x-cmd
```

- **Uso**:

```sh
x gh org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x gh org repo create

crear repositorio de la organización


- **Ejemplos**:

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x gh org repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x gh org repo edit

editar la configuración del repositorio de la organización


- **Ejemplos**:

cambiar el repositorio x-cmd a un repositorio privado

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

renombrar el repositorio "x-cmd" a "myrepo"

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh org repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | '&lt;ruta_del_propietario&gt;/&lt;ruta_del_repositorio&gt;' |


### x gh org issue

listar los issues de la organización


- **Ejemplos**:

listar los issues de la organización x-cmd

```sh
x gh org issue --org x-cmd
```

ver los issues cerrados con la etiqueta "bug" en la organización x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Uso**:

```sh
x gh org issue
```

### x gh org apply

gestionar la organización mediante configuración declarativa


- **Ejemplos**:

usar org.yml para gestionar la organización mediante configuración declarativa

```sh
x gh org apply ./org.yml
```

usar org.yml para gestionar la organización y reemplazar el nombre de alias del usuario 'bot' de la configuración por 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

usar la configuración declarativa de la entrada estándar para gestionar la organización

```sh
cat ./org.yml | x gh org apply -
```

- **Uso**:

```sh
x gh org apply <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo de declaración (yml, json), stdin '-' |
| `#n` | lista de reemplazos de alias |
