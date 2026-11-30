---
url: /es/mod/gh/repo-tag.md
---
# x gh repo tag

gestión de etiquetas del repositorio

## Ejemplos

Crear una etiqueta v0.0.1 para el &lt;commit_sha&gt; del repositorio remoto &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | Listar la lista de etiquetas del repositorio |
| [x gh repo tag info](#x-gh-repo-tag-info) | Mostrar los detalles de la etiqueta |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | Mostrar la información de referencia de la etiqueta |
| [x gh repo tag create](#x-gh-repo-tag-create) | Crear etiqueta del repositorio |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | Eliminar etiqueta del repositorio |


### x gh repo tag ls

Listar la lista de etiquetas del repositorio


- **Uso**:

```sh
x gh repo tag ls
```

### x gh repo tag info

Mostrar los detalles de la etiqueta


- **Uso**:

```sh
x gh repo tag info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta, p. ej. (v0.0.1), o .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

Mostrar la información de referencia de la etiqueta


- **Uso**:

```sh
x gh repo tag ref <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta, p. ej. (v0.0.1) |


### x gh repo tag create

Crear etiqueta del repositorio



::: tip
`--object` normalmente se crea con el último commit de la rama especificada, y el &lt;commit_sha&gt; de la rama lo puedes obtener mediante `x gh repo branch ...`
:::


- **Ejemplos**:

Crear una etiqueta v0.0.1 basada en el &lt;commit_sha&gt; del repositorio remoto &lt;owner/repo&gt;

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **Uso**:

```sh
x gh repo tag create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta, p. ej. (v0.0.1) |


### x gh repo tag rm

Eliminar etiqueta del repositorio


- **Uso**:

```sh
x gh repo tag rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta, p. ej. (v0.0.1) |
