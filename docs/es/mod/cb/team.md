---
url: /es/mod/cb/team.md
---
# x cb team

Gestión de equipos

## Ejemplos

Crear un equipo que tenga acceso al código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar los repositorios de un equipo

```sh
x cb team repo ls --id <team_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | Listar los equipos del usuario o de la organización actuales |
| [x cb team info](#x-cb-team-info) | Obtener información del equipo por nombre |
| [x cb team create](#x-cb-team-create) | Para crear un equipo |
| [x cb team edit](#x-cb-team-edit) | Para editar un equipo |
| [x cb team rm](#x-cb-team-rm) | Para eliminar un equipo |
| [x cb team repo](#x-cb-team-repo) | Gestión de repositorios de equipos de la organización |
| [x cb team member](#x-cb-team-member) | Gestión de miembros del equipo |


### x cb team ls

Listar los equipos del usuario o de la organización actuales


- **Ejemplos**:

Listar los equipos del usuario actual

```sh
x cb team ls
```

Listar los equipos de la organización &lt;org_path&gt;

```sh
x cb team ls --org <org_path>
```

- **Uso**:

```sh
x cb team ls
```

### x cb team info

Obtener información del equipo por nombre


- **Uso**:

```sh
x cb team info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del equipo |


### x cb team create

Para crear un equipo


- **Ejemplos**:

Crear un equipo que tenga acceso al código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del equipo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir el acceso a secciones del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;path&gt; | ruta de la organización |
| `--description` &lt;desc&gt; | descripción del equipo |
| `--units_map` &lt;json&gt; | Permisos correspondientes a la sección del repositorio (parámetro --units) |
| `--permission` &lt;permission&gt; | Permisos de acceso del equipo |
| `--can_create_org_repo` | Los miembros pueden crear nuevos repositorios en la organización |
| `--includes_all_repositories` | El equipo tiene acceso a todos los repositorios |
| `--json`, `-j` | obtener datos JSON sin procesar |


### x cb team edit

Para editar un equipo


- **Uso**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del equipo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir el acceso a secciones del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` &lt;name&gt; | nombre del equipo |
| `--description` &lt;desc&gt; | descripción del equipo |
| `--units_map` &lt;json&gt; | Permisos correspondientes a la sección del repositorio (parámetro --units) |
| `--permission` &lt;permission&gt; | Permisos de acceso del equipo |
| `--can_create_org_repo` | Los miembros pueden crear nuevos repositorios en la organización |
| `--includes_all_repositories` | El equipo tiene acceso a todos los repositorios |
| `--json`, `-j` | obtener datos JSON sin procesar |


### x cb team rm

Para eliminar un equipo


- **Uso**:

```sh
x cb team rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | slug del equipo |


### x cb team repo

Gestión de repositorios de equipos de la organización


- **Ejemplos**:

Listar los repositorios de un equipo

```sh
x cb team repo ls --id <team_id>
```

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Listar los repositorios de un equipo |
| [x cb team repo add](#x-cb-team-repo-add) | Añadir un repositorio existente al equipo |
| [x cb team repo rm](#x-cb-team-repo-rm) | Eliminar el repositorio del equipo de la organización |


### x cb team repo ls

Listar los repositorios de un equipo


- **Uso**:

```sh
x cb team repo ls
```

### x cb team repo add

Añadir un repositorio existente al equipo


- **Ejemplos**:

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x cb team repo add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x cb team repo rm

Eliminar el repositorio del equipo de la organización


- **Uso**:

```sh
x cb team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x cb team member

Gestión de miembros del equipo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Mostrar los miembros de la organización con una interfaz interactiva |
| [x cb team member add](#x-cb-team-member-add) | Añadir un miembro del equipo |
| [x cb team member info](#x-cb-team-member-info) | Mostrar la información de los miembros del equipo |
| [x cb team member rm](#x-cb-team-member-rm) | Eliminar un miembro del equipo |


### x cb team member ls

Mostrar los miembros de la organización con una interfaz interactiva


- **Ejemplos**:

Listar todos los miembros del equipo con una interfaz interactiva

```sh
x cb team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x cb team member ls
```

### x cb team member add

Añadir un miembro del equipo


- **Uso**:

```sh
x cb team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |


### x cb team member info

Mostrar la información de los miembros del equipo


- **Uso**:

```sh
x cb team member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |


### x cb team member rm

Eliminar un miembro del equipo


- **Uso**:

```sh
x cb team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |
