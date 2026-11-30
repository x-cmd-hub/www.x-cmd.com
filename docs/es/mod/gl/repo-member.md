---
url: /es/mod/gl/repo-member.md
---
# x gl repo member

Gestión de miembros del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | Listar los miembros del repositorio |
| [x gl repo member info](#x-gl-repo-member-info) | Mostrar la información del usuario miembro del repositorio |
| [x gl repo member add](#x-gl-repo-member-add) | Añadir miembro al repositorio |
| [x gl repo member edit](#x-gl-repo-member-edit) | Actualizar miembro del repositorio |
| [x gl repo member rm](#x-gl-repo-member-rm) | Eliminar miembro del repositorio |


### x gl repo member ls

Listar los miembros del repositorio


- **Uso**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--query` | Buscar usuarios concretos |
| `--skip_users` | Filtrar los usuarios con el ID especificado |
| `--show_seat_info` | Mostrar la información de plazas de los usuarios |
| `--page` | página de destino |
| `--per_page` | número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo member info

Mostrar la información del usuario miembro del repositorio


- **Uso**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo member add

Añadir miembro al repositorio


- **Ejemplos**:

Añadir el usuario &lt;user_path&gt; como desarrollador (nivel de acceso 30) al repositorio &lt;owner/repo&gt;

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Uso**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |
| `#n` |  |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Un nivel de acceso válido |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--expires_at` | Una cadena de fecha con el formato YEAR-MONTH-DAY |
| `--invite_source` | El origen de la invitación que inicia el proceso de creación del miembro |
| `--tasks_to_be_done` | Tareas en las que el invitado debe centrarse |
| `--tasks_repo_id` | El ID de proyecto en el que crear los issues de tarea |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo member edit

Actualizar miembro del repositorio


- **Uso**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Un nivel de acceso válido |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--expires_at` | Una cadena de fecha con el formato YEAR-MONTH-DAY |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo member rm

Eliminar miembro del repositorio


- **Uso**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--unassign_issuables` | Desasignar elementos asignables |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
