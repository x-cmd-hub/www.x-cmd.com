---
url: /es/mod/tea/team.md
---
# x tea team

gestión de equipos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | Listar los equipos del usuario u organización actuales |
| [x tea team info](#x-tea-team-info) | Obtener información del equipo por nombre |
| [x tea team create](#x-tea-team-create) | Crear un equipo |
| [x tea team edit](#x-tea-team-edit) | Editar un equipo |
| [x tea team rm](#x-tea-team-rm) | Eliminar un equipo |
| [x tea team repo](#x-tea-team-repo) | Gestión de repositorios de equipos de organización |
| [x tea team member](#x-tea-team-member) | Gestión de miembros del equipo |


### x tea team ls

Listar los equipos del usuario u organización actuales


- **Ejemplos**:

Listar los equipos del usuario actual

```sh
x tea team ls
```

Listar los equipos de la organización &lt;org_path&gt;

```sh
x tea team ls --org <org_path>
```

- **Uso**:

```sh
x tea team ls
```

### x tea team info

Obtener información del equipo por nombre


- **Uso**:

```sh
x tea team info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del equipo |


### x tea team create

Crear un equipo


- **Ejemplos**:

Crear un equipo que tenga acceso al código

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

Editar un equipo


- **Uso**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

Eliminar un equipo


- **Uso**:

```sh
x tea team rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | slug del equipo |


### x tea team repo

Gestión de repositorios de equipos de organización


- **Ejemplos**:

Listar los repositorios de un equipo

```sh
x tea team repo ls --id <team_id>
```

Agregar el repositorio existente &lt;repo&gt; al equipo

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Listar los repositorios de un equipo |
| [x tea team repo add](#x-tea-team-repo-add) | Agregar un repositorio existente al equipo |
| [x tea team repo rm](#x-tea-team-repo-rm) | Quitar el repositorio del equipo de la organización |


### x tea team repo ls

Listar los repositorios de un equipo


- **Uso**:

```sh
x tea team repo ls
```

### x tea team repo add

Agregar un repositorio existente al equipo


- **Ejemplos**:

Agregar el repositorio existente &lt;repo&gt; al equipo

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x tea team repo add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x tea team repo rm

Quitar el repositorio del equipo de la organización


- **Uso**:

```sh
x tea team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x tea team member

Gestión de miembros del equipo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Mostrar los miembros de la organización en una interfaz interactiva |
| [x tea team member add](#x-tea-team-member-add) | Agregar un miembro al equipo |
| [x tea team member info](#x-tea-team-member-info) | Mostrar información del miembro del equipo |
| [x tea team member rm](#x-tea-team-member-rm) | Quitar un miembro del equipo |


### x tea team member ls

Mostrar los miembros de la organización en una interfaz interactiva


- **Ejemplos**:

Listar todos los miembros con una interfaz interactiva

```sh
x tea team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x tea team member ls
```

### x tea team member add

Agregar un miembro al equipo


- **Uso**:

```sh
x tea team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |


### x tea team member info

Mostrar información del miembro del equipo


- **Uso**:

```sh
x tea team member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |


### x tea team member rm

Quitar un miembro del equipo


- **Uso**:

```sh
x tea team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |
