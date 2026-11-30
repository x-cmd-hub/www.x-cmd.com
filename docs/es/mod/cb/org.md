---
url: /es/mod/cb/org.md
---
# x cb org

Gestión de organizaciones

## Ejemplos

Listar todas las organizaciones del usuario

```sh
x cb org ls
```

Listar todos los miembros de la organización con una UI interactiva

```sh
x cb org membership ls --org x-cmd
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Listar todos los repositorios de una organización con una UI interactiva

```sh
x cb org repo ls x-cmd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | Listar todas las organizaciones |
| [x cb org info](#x-cb-org-info) | Mostrar información de la organización |
| [x cb org member](#x-cb-org-member) | gestión de membresías de la organización |
| [x cb org repo](#x-cb-org-repo) | gestión de repositorios de la organización |


### x cb org ls

Listar todas las organizaciones


- **Ejemplos**:

Listar todas las organizaciones del usuario

```sh
x cb org ls
```

Listar todas las organizaciones del usuario &lt;user&gt;

```sh
x cb org ls --user <user>
```

- **Uso**:

```sh
x cb org ls
```

### x cb org info

Mostrar información de la organización


- **Ejemplos**:

Listar los detalles de la organización x-cmd

```sh
x cb org info x-cmd
```

- **Uso**:

```sh
x cb org info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x cb org member

gestión de membresías de la organización


- **Ejemplos**:

Listar todos los miembros de la organización con una UI interactiva

```sh
x cb org membership ls --org x-cmd
```

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Mostrar la membresía de la organización con una UI interactiva |
| [x cb org member ll](#x-cb-org-member-ll) | Listar los miembros de la organización |
| [x cb org member rm](#x-cb-org-member-rm) | Eliminar la membresía de la organización |


### x cb org member ls

Mostrar la membresía de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd usando una UI interactiva

```sh
x cb org membership ls --org x-cmd
```

- **Uso**:

```sh
x cb org member|membership ls
```

### x cb org member ll

Listar los miembros de la organización


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd usando una tabla de terminal

```sh
x fjo org membership ll --org x-cmd
```

- **Uso**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Eliminar la membresía de la organización


- **Ejemplos**:

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Uso**:

```sh
x cb org member|membership rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |


### x cb org repo

gestión de repositorios de la organización


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Mostrar los repositorios de la organización con una UI interactiva |
| [x cb org repo ll](#x-cb-org-repo-ll) | Listar los repositorios de la organización |
| [x cb org repo create](#x-cb-org-repo-create) | Crear un repositorio de organización |
| [x cb org repo edit](#x-cb-org-repo-edit) | Editar la configuración del repositorio de la organización |


### x cb org repo ls

Mostrar los repositorios de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los repositorios de una organización con una UI interactiva

```sh
x cb org repo ls x-cmd
```

- **Uso**:

```sh
x cb org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x cb org repo ll

Listar los repositorios de la organización


- **Ejemplos**:

Listar todos los repositorios de una organización con una tabla

```sh
x cb org repo ll x-cmd
```

- **Uso**:

```sh
x cb org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x cb org repo create

Crear un repositorio de organización


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x cb org repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x cb org repo edit

Editar la configuración del repositorio de la organización


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Cambiar el nombre del repositorio "x-cmd" a "myrepo"

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x cb org repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
