---
url: /es/mod/gl/repo-mr.md
---
# x gl repo mr

Gestión de solicitudes de fusión del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | Listar las solicitudes de merge del proyecto |
| [x gl repo mr create](#x-gl-repo-mr-create) | Crear solicitudes de merge del proyecto |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | Editar las solicitudes de merge del proyecto |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | Fusionar las solicitudes de merge del proyecto |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | Eliminar las solicitudes de merge del proyecto |
| [x gl repo mr info](#x-gl-repo-mr-info) | Obtener información de las solicitudes de merge del proyecto |


### x gl repo mr ls

Listar las solicitudes de merge del proyecto


- **Uso**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

Crear solicitudes de merge del proyecto


- **Ejemplos**:

En el repositorio &lt;owner/repo&gt;, crear una solicitud de merge titulada &lt;title&gt; desde la rama &lt;source_branch&gt; hacia la rama &lt;target_branch&gt;

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Uso**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

Editar las solicitudes de merge del proyecto


- **Ejemplos**:

editar el título de la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Uso**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl repo mr merge

Fusionar las solicitudes de merge del proyecto


- **Ejemplos**:

Fusionar la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl repo mr|pr merge <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl repo mr rm

Eliminar las solicitudes de merge del proyecto


- **Ejemplos**:

eliminar la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl repo mr|pr rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl repo mr info

Obtener información de las solicitudes de merge del proyecto


- **Ejemplos**:

obtener la información de la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl repo mr|pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |
