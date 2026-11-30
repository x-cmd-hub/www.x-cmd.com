---
url: /es/mod/gt/user.md
---
# x gt user

Gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Mostrar información del usuario |
| [x gt user email](#x-gt-user-email) | Listar correos del usuario actual |
| [x gt user issue](#x-gt-user-issue) | Listar issues del usuario |
| [x gt user ssh](#x-gt-user-ssh) | Gestión de claves públicas del usuario |
| [x gt user repo](#x-gt-user-repo) | Gestión de repositorios del usuario |


### x gt user info

Mostrar información del usuario


- **Ejemplos**:

Mostrar información del usuario actual

```sh
x gt user info
```

Mostrar información del usuario &lt;username&gt;

```sh
x gt user info <username>
```

- **Uso**:

```sh
x gt user info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt user email

Listar correos del usuario actual


- **Uso**:

```sh
x gt user email [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt user issue

Listar issues del usuario


- **Uso**:

```sh
x gt user issue [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | Filtro de issues |
| `--state` &lt;state&gt; | Estado de la issue |
| `--direction` &lt;desc,asc&gt; | Dirección de ordenamiento |
| `--labels` &lt;labels(separator ,)&gt; | Filtrar por etiquetas |
| `--since` &lt;ISO 8601&gt; | Hora de inicio de la actualización |
| `--schedule` &lt;ISO 8601&gt; | Fecha de inicio planificada |
| `--deadline` &lt;ISO 8601&gt; | Fecha límite planificada |
| `--created_at` &lt;ISO 8601&gt; | Hora de creación de la issue |
| `--finished_at` &lt;ISO 8601&gt; | Hora de finalización de la issue |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt user ssh

Gestión de claves públicas del usuario


- **Ejemplos**:

Listar la clave pública SSH del usuario actual

```sh
x gt user ssh ls
```

Usar stdin para pasar la clave pública y crear la clave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | Listar las claves públicas SSH del usuario |
| [x gt user ssh create](#x-gt-user-ssh-create) | Crear una clave pública SSH para el usuario |
| [x gt user ssh info](#x-gt-user-ssh-info) | Mostrar la información de una clave pública SSH |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Eliminar una clave pública SSH del usuario |


### x gt user ssh ls

Listar las claves públicas SSH del usuario


- **Uso**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar el nombre de usuario. por defecto es el usuario actual |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos csv |
| `--yml` | Salida de datos yml |


### x gt user ssh create

Crear una clave pública SSH para el usuario


- **Ejemplos**:

Crear una clave pública SSH y el título de la clave es &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para pasar la clave pública SSH y crearla

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Uso**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave pública SSH, stdin '-' |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--title` &lt;title&gt; | Un nombre descriptivo para la nueva clave. por defecto es el prefijo de la clave |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt user ssh info

Mostrar la información de una clave pública SSH


- **Uso**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de clave pública (obtener con `x gt user ssh ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt user ssh rm

Eliminar una clave pública SSH del usuario


- **Uso**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de clave pública (obtener con `x gt user ssh ls`) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yes`, `-y` | Ignorar la confirmación de eliminación |


### x gt user repo

Gestión de repositorios del usuario


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | Listar repositorios del usuario |
| [x gt user repo ls](#x-gt-user-repo-ls) | UI interactiva para mostrar los repositorios del usuario |
| [x gt user repo create](#x-gt-user-repo-create) | Crear un repositorio para el usuario actual |


### x gt user repo ll

Listar repositorios del usuario


- **Ejemplos**:

Listar los repositorios del usuario actual

```sh
x gt user repo ls
```

Listar los repositorios del usuario &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Uso**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositorio |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliación de repositorio |
| `--direction` &lt;direction_way&gt; | Dirección de ordenamiento |
| `--sort` &lt;sort_way&gt; | Método de ordenamiento |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos csv |
| `--yml` | Salida de datos yml |


### x gt user repo ls

UI interactiva para mostrar los repositorios del usuario


- **Ejemplos**:

UI interactiva para mostrar los repositorios del usuario actual

```sh
x gt user repo ls
```

UI interactiva para mostrar los repositorios del usuario &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Uso**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtrar por tipo de repositorio |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtrar por afiliación de repositorio |
| `--direction` &lt;direction_way&gt; | Dirección de ordenamiento |
| `--sort` &lt;sort_way&gt; | Método de ordenamiento |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |


### x gt user repo create

Crear un repositorio para el usuario actual


- **Uso**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Acceso al repositorio |
| `-p`, `--path` &lt;path&gt; | Ruta del repositorio |
| `--description` &lt;desc&gt; | Descripción del repositorio |
| `--homepage` &lt;url&gt; | Página de inicio del repositorio |
| `--gitignore_template` &lt;template_name&gt; | Plantilla de Git Ignore |
| `--license_template` &lt;license_name&gt; | Plantilla de licencia |
| `--no_issue` | Deshabilitar issues del repositorio |
| `--no_wiki` | Deshabilitar wiki del repositorio |
| `--no_comment` | Deshabilitar comentarios del repositorio |
| `--auto_init` | Inicializar el repositorio con README |
| `--json`, `-j` | Salida de datos JSON en bruto |
