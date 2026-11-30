---
url: /es/mod/gt/repo-release.md
---
# x gt repo release

gestión de releases del repositorio

## Ejemplos

Listar todas las versiones publicadas del repositorio x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Crear en x-cmd/x-cmd el release v1.1.0 con la descripción '# v1.1.0' en la rama main

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Subir un archivo como adjunto a un release del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Listar todos los adjuntos de un release del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | Listar las versiones del repositorio |
| [x gt repo release create](#x-gt-repo-release-create) | Crear una versión del repositorio |
| [x gt repo release info](#x-gt-repo-release-info) | Mostrar la información detallada del repositorio |
| [x gt repo release edit](#x-gt-repo-release-edit) | Actualizar la información de la versión |
| [x gt repo release rm](#x-gt-repo-release-rm) | Eliminar la versión del repositorio |
| [x gt repo release latest](#x-gt-repo-release-latest) | Mostrar la última versión |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | Gestión de adjuntos de versiones del repositorio |


### x gt repo release ls

Listar las versiones del repositorio


- **Ejemplos**:

Listar todas las versiones publicadas del repositorio x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gt repo release ls
```

### x gt repo release create

Crear una versión del repositorio


- **Ejemplos**:

Crear una versión llamada v1.1.0 con la descripción '# v1.1.0' en la rama main de x-cmd/x-cmd

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x gt repo release create
```

### x gt repo release info

Mostrar la información detallada del repositorio


- **Ejemplos**:

Mostrar la información de la versión con ID &lt;release_id&gt; en el repositorio x-cmd/x-cmd

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gt repo release info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de versión (obténgalo con `x gt repo release ls`) |


### x gt repo release edit

Actualizar la información de la versión


- **Ejemplos**:

Editar la versión con ID &lt;release_id&gt; como versión preliminar

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x gt repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de versión (obténgalo con `x gt repo release ls`) |


### x gt repo release rm

Eliminar la versión del repositorio


- **Ejemplos**:

Eliminar la versión con ID &lt;release_id&gt; en el repositorio x-cmd/x-cmd

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x gt repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de versión (obténgalo con `x gt repo release ls`) |


### x gt repo release latest

Mostrar la última versión


- **Ejemplos**:

Mostrar la última versión de x-cmd/x-cmd

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gt repo release latest
```

### x gt repo release attachment

Gestión de adjuntos de versiones del repositorio


- **Ejemplos**:

Subir &lt;file_path&gt; como adjunto a la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Listar todos los adjuntos de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Eliminar el adjunto &lt;attachment_id&gt; de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | Listar los adjuntos de las versiones |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Obtener la información del adjunto de la versión |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Subir un archivo como adjunto de la versión |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Descargar el adjunto de la versión |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Eliminar el adjunto de la versión |


### x gt repo release attachment ls

Listar los adjuntos de las versiones


- **Ejemplos**:

Listar todos los adjuntos de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Salida de la lista de adjuntos de la versión &lt;release_id&gt; como JSON en bruto

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Uso**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Obtener la información del adjunto de la versión


- **Ejemplos**:

Mostrar la información del adjunto &lt;attachment_id&gt; en la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto de la versión (obténgalo con `x gt repo release attachment ls`) |


### x gt repo release attachment upload

Subir un archivo como adjunto de la versión



::: tip
Lee el archivo desde stdin pasando `-` como &lt;file_path&gt;. El nombre del adjunto usa por defecto el nombre de archivo del argumento de ruta.
:::


- **Ejemplos**:

Subir &lt;file_path&gt; como adjunto a la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Uso**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo adjunto que se va a subir. Use `-` para leer desde stdin |


### x gt repo release attachment download

Descargar el adjunto de la versión


- **Ejemplos**:

Descargar el adjunto &lt;attachment_id&gt; de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd al directorio actual

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Descargar el adjunto &lt;attachment_id&gt; de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd en el directorio ./dist

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto de la versión (obténgalo con `x gt repo release attachment ls`) |


### x gt repo release attachment rm

Eliminar el adjunto de la versión


- **Ejemplos**:

Eliminar el adjunto &lt;attachment_id&gt; de la versión &lt;release_id&gt; del repositorio x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Uso**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del adjunto de la versión (obténgalo con `x gt repo release attachment ls`) |
