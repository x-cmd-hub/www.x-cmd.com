---
url: /es/mod/gt/org.md
---
# x gt org

Gestión de organizaciones

## Ejemplos

Listar todas las organizaciones del usuario

```sh
x gt org ls
```

Añadir el miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

Listar todos los repositorios públicos de una organización con UI interactiva

```sh
x gt org repo ls --type public x-cmd
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

Ver incidencias cerradas con la etiqueta "bug" en la organización x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | Listar todas las organizaciones |
| [x gt org info](#x-gt-org-info) | Mostrar información de la organización |
| [x gt org create](#x-gt-org-create) | Crear organización |
| [x gt org membership](#x-gt-org-membership) | gestión de membresías de la organización |
| [x gt org repo](#x-gt-org-repo) | gestión de repositorios de la organización |
| [x gt org issue](#x-gt-org-issue) | listar los issues de la organización |
| [x gt org apply](#x-gt-org-apply) | gestionar la organización mediante configuración declarativa |


### x gt org ls

Listar todas las organizaciones


- **Ejemplos**:

Listar todas las organizaciones del usuario

```sh
x gt org ls
```

- **Uso**:

```sh
x gt org ls
```

### x gt org info

Mostrar información de la organización


- **Ejemplos**:

Ver la información sobre la organización x-cmd

```sh
x gt org info x-cmd
```

- **Uso**:

```sh
x gt org info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x gt org create

Crear organización


- **Ejemplos**:

Crear una organización llamada &lt;org&gt;

```sh
x gt org create <org>
```

- **Uso**:

```sh
x gt org create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la organización |


### x gt org membership

gestión de membresías de la organización


- **Ejemplos**:

Listar todos los miembros de la organización con una UI interactiva

```sh
x gt org membership ls --org x-cmd
```

Añadir al miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | Mostrar la membresía de la organización con una UI interactiva |
| [x gt org membership ll](#x-gt-org-membership-ll) | Listar los miembros de la organización |
| [x gt org membership info](#x-gt-org-membership-info) | Mostrar información de la membresía del equipo |
| [x gt org membership add](#x-gt-org-membership-add) | Añadir un miembro a la organización |
| [x gt org membership edit](#x-gt-org-membership-edit) | Actualizar el rol de membresía de la organización |
| [x gt org membership rm](#x-gt-org-membership-rm) | Eliminar la membresía de la organización |


### x gt org membership ls

Mostrar la membresía de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd con una UI interactiva

```sh
x gt org membership ls --org x-cmd
```

- **Uso**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Dirección del espacio de la organización |
| `--role` &lt;all,member,admin"&gt; | Filtro de rol de miembro |
| `--page` &lt;num&gt; | Página objetivo |
| `--per_page` &lt;num&gt; | Cantidad de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt org membership ll

Listar los miembros de la organización


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd con una tabla de terminal

```sh
x gt org membership ll --org x-cmd
```

- **Uso**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Dirección del espacio de la organización |
| `--role` &lt;all,member,admin"&gt; | Filtro de rol de miembro |
| `--page` &lt;num&gt; | Página objetivo |
| `--per_page` &lt;num&gt; | Cantidad de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt org membership info

Mostrar información de la membresía del equipo


- **Ejemplos**:

Ver la información del miembro &lt;user&gt; en la organización &lt;org&gt;

```sh
x gt org membership info --org <org> <user>
```

- **Uso**:

```sh
x gt org membership|member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |


### x gt org membership add

Añadir un miembro a la organización


- **Ejemplos**:

Añadir al miembro &lt;user&gt; a &lt;org&gt;

```sh
x gt org membership add --org <org> <user>
```

Añadir al miembro &lt;user&gt; a &lt;org&gt; y concederle privilegios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Uso**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |
| `#1` | Ruta de inicio de sesion del usuario |


### x gt org membership edit

Actualizar el rol de membresía de la organización


- **Ejemplos**:

Editar al miembro &lt;user&gt; de la organización &lt;org&gt; con privilegios de administrador

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Uso**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesion del usuario |


### x gt org membership rm

Eliminar la membresía de la organización


- **Ejemplos**:

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Uso**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de inicio de sesión del usuario |
| `#n` |  |


### x gt org repo

gestión de repositorios de la organización


- **Ejemplos**:

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

cambiar el repositorio x-cmd a un repositorio privado

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | mostrar los repositorios de la organización con una UI interactiva |
| [x gt org repo ll](#x-gt-org-repo-ll) | listar los repositorios de la organización |
| [x gt org repo create](#x-gt-org-repo-create) | crear repositorio de la organización |
| [x gt org repo edit](#x-gt-org-repo-edit) | editar la configuración del repositorio de la organización |


### x gt org repo ls

mostrar los repositorios de la organización con una UI interactiva


- **Ejemplos**:

listar todos los repositorios públicos de una organización con una UI interactiva

```sh
x gt org repo ls --type public x-cmd
```

- **Uso**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtrar por tipo |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt org repo ll

listar los repositorios de la organización


- **Ejemplos**:

listar todos los repositorios públicos de una organización con una tabla

```sh
x gt org repo ll --type public x-cmd
```

- **Uso**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtrar por tipo |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt org repo create

crear repositorio de la organización


- **Ejemplos**:

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Ruta del espacio de la organización |
| `-p`, `--path` &lt;path&gt; | Ruta del repositorio |
| `--description` &lt;desc&gt; | Descripción del repositorio |
| `--homepage` &lt;url&gt; | Página de inicio del repositorio |
| `--gitignore_template` &lt;template_name&gt; | Plantilla de Git Ignore |
| `--license_template` &lt;license_name&gt; | Plantilla de licencia |
| `--json`, `-j` | Salida de datos JSON sin procesar |
| `--no_issue` | Prohibir issues del repositorio |
| `--no_wiki` | Prohibir el wiki del repositorio |
| `--no_comment` | Prohibir comentarios en el repositorio |
| `--auto_init` | Inicializar el repositorio con README |


### x gt org repo edit

editar la configuración del repositorio de la organización


- **Ejemplos**:

cambiar el repositorio x-cmd a un repositorio privado

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

renombrar el repositorio "x-cmd" a "myrepo"

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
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


### x gt org issue

listar los issues de la organización


- **Ejemplos**:

listar los issues de la organización x-cmd

```sh
x gt org issue --org x-cmd
```

ver los issues cerrados con la etiqueta "bug" en la organización x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Uso**:

```sh
x gt org issue [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Ruta de la organización |
| `--direction` &lt;asc,desc&gt; | Dirección de ordenación |
| `--sort` &lt;created,updated&gt; | Forma de ordenación |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado del issue |
| `--filter` &lt;assigned,created,all&gt; | Filtro de issues |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Cantidad de datos por página |
| `--json`, `-j` | Generar datos JSON en bruto |


### x gt org apply

gestionar la organización mediante configuración declarativa


- **Ejemplos**:

usar org.yml para gestionar la organización mediante configuración declarativa

```sh
x gt org apply ./org.yml
```

usar org.yml para gestionar la organización y asignar el alias 'x-cmd-bot' al usuario 'bot' de la configuración

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

usar la configuración declarativa de la entrada estándar para gestionar la organización

```sh
cat ./org.yml | x gt org apply -
```

- **Uso**:

```sh
x gt org apply <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo de declaración (yml, json), stdin '-' |
| `#n` | lista de nombres de alias |
