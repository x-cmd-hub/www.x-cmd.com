---
url: /es/mod/gh/repo-release.md
---
# x gh repo release

gestión de versiones del repositorio

## Ejemplos

Listar todas las versiones publicadas del repositorio x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Crear una versión para la etiqueta v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | Listar las versiones del repositorio |
| [x gh repo release create](#x-gh-repo-release-create) | Crear una versión del repositorio |
| [x gh repo release edit](#x-gh-repo-release-edit) | Actualizar la información de la versión |
| [x gh repo release info](#x-gh-repo-release-info) | Mostrar información detallada de la versión |
| [x gh repo release latest](#x-gh-repo-release-latest) | Mostrar la última versión |
| [x gh repo release rm](#x-gh-repo-release-rm) | Eliminar la versión del repositorio |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | Gestión de los adjuntos de la versión |


### x gh repo release ls

Listar las versiones del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas del repositorio x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo release ls
```

### x gh repo release create

Crear una versión del repositorio


- **Ejemplos**:

Crear una versión para la etiqueta v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Crear una versión llamada v1.1.0 con la descripción '# v1.1.0' en la rama main del repositorio x-cmd/x-cmd

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x gh repo release create
```

### x gh repo release edit

Actualizar la información de la versión


- **Ejemplos**:

Editar la versión con ID &lt;release_id&gt; como versión preliminar

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x gh repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la release (obténgalo con `x gh repo release ls`) |


### x gh repo release info

Mostrar información detallada de la versión


- **Ejemplos**:

Mostrar la información de la versión con ID &lt;release_id&gt; en el repositorio x-cmd/x-cmd

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gh repo release info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión (obtener con `x gh repo release ls`) |


### x gh repo release latest

Mostrar la última versión


- **Ejemplos**:

Mostrar la última versión de x-cmd/x-cmd

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gh repo release latest
```

### x gh repo release rm

Eliminar la versión del repositorio


- **Ejemplos**:

Eliminar la versión con ID &lt;release_id&gt; en el repositorio x-cmd/x-cmd

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gh repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión (obtener con `x gh repo release ls`) |


### x gh repo release attachment

Gestión de los adjuntos de la versión


- **Ejemplos**:

Listar todos los recursos adjuntos de la versión con ID &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Descargar todos los adjuntos de la versión con ID &lt;release_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | Listar los adjuntos de la versión |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Obtener información de un adjunto de la versión |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Subir un adjunto de la versión |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Editar la información del adjunto de la versión |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Eliminar un adjunto de la versión |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Descargar los adjuntos especificados de la versión |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Descargar todos los adjuntos de la versión especificada |


### x gh repo release attachment ls

Listar los adjuntos de la versión


- **Ejemplos**:

Listar todos los recursos adjuntos de la versión con ID &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Obtener información de un adjunto de la versión


- **Ejemplos**:

Mostrar la información del adjunto con ID &lt;attachment_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto (obtener con `x gh repo release attachment ls`) |


### x gh repo release attachment upload

Subir un adjunto de la versión


- **Ejemplos**:

Subir el archivo &lt;file_path&gt; como adjunto de la versión &lt;releaese_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Uso**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo adjunto que se va a subir, stdin '-' |


### x gh repo release attachment edit

Editar la información del adjunto de la versión


- **Ejemplos**:

Renombrar los adjuntos del repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto (obténgalo con `x gh repo release attachment ls`) |


### x gh repo release attachment rm

Eliminar un adjunto de la versión


- **Ejemplos**:

Eliminar el adjunto con ID &lt;attachment_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto (obtener con `x gh repo release attachment ls`) |


### x gh repo release attachment download

Descargar los adjuntos especificados de la versión


- **Ejemplos**:

Descargar el adjunto con ID &lt;attachment_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto (obtener con `x gh repo release attachment ls`) |


### x gh repo release attachment downloadall

Descargar todos los adjuntos de la versión especificada


- **Ejemplos**:

Descargar todos los adjuntos de la versión con ID &lt;release_id&gt; en el repositorio &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Uso**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la versión |
