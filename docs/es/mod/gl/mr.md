---
url: /es/mod/gl/mr.md
---
# x gl mr

abreviatura de `x gl repo mr`

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | Listar las solicitudes de merge del proyecto |
| [x gl mr create](#x-gl-mr-create) | Crear solicitudes de merge del proyecto |
| [x gl mr edit](#x-gl-mr-edit) | Editar las solicitudes de merge del proyecto |
| [x gl mr merge](#x-gl-mr-merge) | Fusionar las solicitudes de merge del proyecto |
| [x gl mr rm](#x-gl-mr-rm) | Eliminar las solicitudes de merge del proyecto |
| [x gl mr info](#x-gl-mr-info) | Obtener información de las solicitudes de merge del proyecto |


### x gl mr ls

Listar las solicitudes de merge del proyecto


- **Uso**:

```sh
x gl mr ls
```

### x gl mr create

Crear solicitudes de merge del proyecto


- **Ejemplos**:

En el repositorio &lt;owner/repo&gt;, crear una solicitud de merge titulada &lt;title&gt; desde la rama &lt;source_branch&gt; hacia la rama &lt;target_branch&gt;

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Uso**:

```sh
x gl mr create
```

### x gl mr edit

Editar las solicitudes de merge del proyecto


- **Ejemplos**:

editar el título de la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Uso**:

```sh
x gl mr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl mr merge

Fusionar las solicitudes de merge del proyecto


- **Ejemplos**:

Fusionar la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr merge <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl mr rm

Eliminar las solicitudes de merge del proyecto


- **Ejemplos**:

eliminar la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |


### x gl mr info

Obtener información de las solicitudes de merge del proyecto


- **Ejemplos**:

obtener la información de la solicitud de merge con id 16533 en el repositorio &lt;owner/repo&gt;

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Uso**:

```sh
x gl mr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la solicitud de merge |
