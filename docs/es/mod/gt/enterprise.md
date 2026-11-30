---
url: /es/mod/gt/enterprise.md
---
# x gt enterprise

Gestión de empresas

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | Listar todas las empresas |
| [x gt enterprise info](#x-gt-enterprise-info) | Mostrar información detallada de la empresa |
| [x gt enterprise repo](#x-gt-enterprise-repo) | Gestión de repositorios empresariales |
| [x gt enterprise member](#x-gt-enterprise-member) | Gestión de miembros empresariales |
| [x gt enterprise issue](#x-gt-enterprise-issue) | Gestión de incidencias empresariales |


### x gt enterprise ls

Listar todas las empresas


- **Uso**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Mostrar información detallada de la empresa


- **Uso**:

```sh
x gt enterprise|ent info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección del espacio empresarial |


### x gt enterprise repo

Gestión de repositorios empresariales


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | Listar repositorios empresariales |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Mostrar repositorios empresariales en una interfaz interactiva |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Crear repositorio empresarial |


### x gt enterprise repo ls

Listar repositorios empresariales


- **Uso**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección del espacio empresarial |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | Filtrar por tipo de repositorio |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--direct` | Solo obtener repositorios directos |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt enterprise repo ll

Mostrar repositorios empresariales en una interfaz interactiva


- **Uso**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección del espacio empresarial |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | Tipo |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--direct` | Solo obtener repositorios directos |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt enterprise repo create

Crear repositorio empresarial


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Crear el repositorio &lt;repo_name&gt; en la empresa &lt;enterprise&gt;

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Uso**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | Dirección del espacio empresarial |
| `-p`, `--path` &lt;repo_path&gt; | Ruta del repositorio |
| `--access` &lt;private,public,innerSource&gt; | Acceso al repositorio |
| `--description` &lt;desc&gt; | Descripción |
| `--homepage` &lt;url&gt; | Página de inicio |
| `--gitignore_template` &lt;template_name&gt; | Plantilla de Git Ignore |
| `--license_template` &lt;license_name&gt; | Plantilla de licencia |
| `--project_creator` &lt;username&gt; | Gestor del repositorio |
| `--members` &lt;login or email(separator ,)&gt; | Miembros(usuario o correo electrónico) |
| `--no_issue` | Deshabilitar issues del repositorio |
| `--no_wiki` | Deshabilitar wiki del repositorio |
| `--no_comment` | Deshabilitar comentarios del repositorio |
| `--auto_init` | Inicializar el repositorio con README |
| `--outsourced` | Marcar el repositorio como externo |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt enterprise member

Gestión de miembros empresariales


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Mostrar repositorios de miembros empresariales en una interfaz interactiva |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | Listar miembros empresariales |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Añadir miembro empresarial |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Editar información del miembro empresarial |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Mostrar información del usuario miembro |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Eliminar miembro |


### x gt enterprise member ls

Mostrar repositorios de miembros empresariales en una interfaz interactiva


- **Uso**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Dirección del espacio empresarial |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de rol |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt enterprise member ll

Listar miembros empresariales


- **Uso**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Dirección del espacio empresarial |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtrar por tipo de rol |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV |
| `--yml` | Salida de datos YML |


### x gt enterprise member add

Añadir miembro empresarial


- **Uso**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección de inicio de sesión del usuario |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Dirección del espacio empresarial |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | Rol del miembro |
| `--email` &lt;email&gt; | Correo electrónico del miembro |
| `--name` &lt;mark_name&gt; | Nombre real del miembro(nombre de nota) |


### x gt enterprise member edit

Editar información del miembro empresarial


- **Uso**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección de inicio de sesión del usuario |


### x gt enterprise member info

Mostrar información del usuario miembro


- **Uso**:

```sh
x gt enterprise|ent member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección de inicio de sesión del usuario |


### x gt enterprise member rm

Eliminar miembro


- **Uso**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Dirección de inicio de sesión del usuario |


### x gt enterprise issue

Gestión de incidencias empresariales


- **Ejemplos**:

Listar todas las incidencias abiertas asignadas a &lt;username&gt; en la empresa &lt;enterprise&gt;

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | Listar incidencias empresariales |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Obtener información de la incidencia empresarial |


### x gt enterprise issue ls

Listar incidencias empresariales


- **Uso**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Dirección del espacio empresarial |
| `--direction` &lt;asc,desc&gt; | Dirección de ordenación |
| `--sort` &lt;created,updated&gt; | Método de ordenación |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado de la incidencia |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--milestone` &lt;id&gt; | ID de hito |
| `--assignee` &lt;username&gt; | Responsable |
| `--creator` &lt;username&gt; | Creador |
| `--program` &lt;project_name&gt; | Nombre del programa |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gt enterprise issue info

Obtener información de la incidencia empresarial


- **Uso**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de incidencia(distingue mayúsculas. Sin #) |
