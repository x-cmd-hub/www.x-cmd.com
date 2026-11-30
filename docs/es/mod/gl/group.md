---
url: /es/mod/gl/group.md
---
# x gl group

Gestión de grupos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | Listar todos los grupos |
| [x gl group info](#x-gl-group-info) | Mostrar información del grupo |
| [x gl group create](#x-gl-group-create) | Crear grupo |
| [x gl group edit](#x-gl-group-edit) | Actualizar grupo |
| [x gl group rm](#x-gl-group-rm) | Eliminar grupo |
| [x gl group member](#x-gl-group-member) | gestión de miembros del grupo |
| [x gl group repo](#x-gl-group-repo) | gestión de repositorios del grupo |
| [x gl group mr](#x-gl-group-mr) | Listar las solicitudes de combinación del grupo |
| [x gl group variable](#x-gl-group-variable) | gestión de variables de grupo |


### x gl group ls

Listar todos los grupos


- **Uso**:

```sh
x gl group ls
```

### x gl group info

Mostrar información del grupo


- **Uso**:

```sh
x gl group info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;group_path&gt; o .id=&lt;group_id&gt; |


### x gl group create

Crear grupo


- **Uso**:

```sh
x gl group create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del grupo |


### x gl group edit

Actualizar grupo


- **Uso**:

```sh
x gl group edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;group_path&gt; o .id=&lt;group_id&gt; |


### x gl group rm

Eliminar grupo


- **Uso**:

```sh
x gl group rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;group_path&gt; o .id=&lt;group_id&gt; |


### x gl group member

gestión de miembros del grupo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | Listar miembros del grupo |
| [x gl group member info](#x-gl-group-member-info) | Mostrar información del usuario miembro del grupo |
| [x gl group member add](#x-gl-group-member-add) | Añadir miembro del grupo |
| [x gl group member edit](#x-gl-group-member-edit) | Actualizar miembro del grupo |
| [x gl group member rm](#x-gl-group-member-rm) | Eliminar miembro del grupo |


### x gl group member ls

Listar miembros del grupo


- **Uso**:

```sh
x gl group member ls
```

### x gl group member info

Mostrar información del usuario miembro del grupo


- **Uso**:

```sh
x gl group member info <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

Añadir miembro del grupo


- **Uso**:

```sh
x gl group member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

Actualizar miembro del grupo


- **Uso**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

Eliminar miembro del grupo


- **Uso**:

```sh
x gl group member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_path&gt; o .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

gestión de repositorios del grupo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | Listar todos los grupos |


### x gl group repo ls

Listar todos los grupos


- **Uso**:

```sh
x gl group repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID o la ruta del grupo |


### x gl group mr

Listar las solicitudes de combinación del grupo


- **Uso**:

```sh
x gl group mr
```

### x gl group variable

gestión de variables de grupo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | Listar las variables de grupo |
| [x gl group variable info](#x-gl-group-variable-info) | Mostrar información de las variables de grupo |
| [x gl group variable create](#x-gl-group-variable-create) | Crear variable de grupo |
| [x gl group variable edit](#x-gl-group-variable-edit) | Actualizar variable de grupo |
| [x gl group variable rm](#x-gl-group-variable-rm) | Eliminar variable de grupo |


### x gl group variable ls

Listar las variables de grupo


- **Uso**:

```sh
x gl group variable ls
```

### x gl group variable info

Mostrar información de las variables de grupo


- **Uso**:

```sh
x gl group variable info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave de una variable |


### x gl group variable create

Crear variable de grupo


- **Uso**:

```sh
x gl group variable create
```

### x gl group variable edit

Actualizar variable de grupo


- **Uso**:

```sh
x gl group variable edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave de una variable |


### x gl group variable rm

Eliminar variable de grupo


- **Uso**:

```sh
x gl group variable rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave de una variable |
