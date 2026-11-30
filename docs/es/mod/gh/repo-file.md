---
url: /es/mod/gh/repo-file.md
---
# x gh repo file

gestión de colaboradores del repositorio

## Ejemplos

Listar el contenido del directorio raíz del repositorio

```sh
x gh repo file ls --repo <owner/repo>
```

Listar el contenido del directorio &lt;dir&gt; especificado del repositorio

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Subir el archivo local &lt;base_file_path&gt; a &lt;target_file_path&gt; de la rama por defecto del repositorio github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | Listar el contenido del directorio del repositorio |
| [x gh repo file tree](#x-gh-repo-file-tree) | Listar el árbol de contenido del directorio del repositorio |
| [x gh repo file upload](#x-gh-repo-file-upload) | Subir un archivo al repositorio |
| [x gh repo file download](#x-gh-repo-file-download) | Descargar un archivo del repositorio |


### x gh repo file ls

Listar el contenido del directorio del repositorio



::: tip
Si desea listar todos los archivos, puede usar el comando `x gh repo file tree`
:::


- **Uso**:

```sh
x gh repo file ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio del repositorio. Por defecto es la ruta raíz |


### x gh repo file tree

Listar el árbol de contenido del directorio del repositorio



::: tip
El límite del arreglo de árbol es de 100.000 entradas con un tamaño máximo de 7 MB al usar el parámetro recursivo.
:::


- **Uso**:

```sh
x gh repo file tree <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | SHA del árbol de destino. Por defecto es la ruta raíz del repositorio |


### x gh repo file upload

Subir un archivo al repositorio


- **Ejemplos**:

Subir el archivo local &lt;base_file_path&gt; a &lt;target_file_path&gt; de la rama por defecto del repositorio github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Uso**:

```sh
x gh repo file upload <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del repositorio de destino de la subida |


### x gh repo file download

Descargar un archivo del repositorio


- **Uso**:

```sh
x gh repo file download <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de destino en el repositorio |
| `#2` | Descargar a la ruta de archivo local especificada. (Opcional: directorio actual) |
