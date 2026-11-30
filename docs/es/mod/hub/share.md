---
url: /es/mod/hub/share.md
---
# x hub share

Gestionar enlaces de compartición de archivos en la nube (por defecto, crear).

Cuando el nombre del archivo termina en .zip, el backend lo extrae automáticamente en una compartición de varios archivos; en caso contrario, se crea una compartición de un solo archivo.

## Ejemplos

Crear un enlace de compartición permanente para el archivo de la nube me:demo/example.txt

```sh
x hub share demo/example.txt
```

Crear un enlace de compartición de 1 hora para el archivo de la nube me:demo/example.txt

```sh
x hub share --expires 3600 demo/example.txt
```

Crear un enlace de compartición protegido por contraseña para el archivo de la nube me:demo/example.txt

```sh
x hub share --password <password> demo/example.txt
```

Subir directamente el archivo local ./local.txt para crear una compartición (no entra en la biblioteca de archivos de la nube)

```sh
x hub share --file ./local.txt
```

Subir directamente una imagen local con album/photo.jpg como ruta de visualización en la URL

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Crear un enlace de compartición de varios archivos para un archivo zip de la nube (el backend lo extrae automáticamente por la extensión .zip)

```sh
x hub share <path/to/archive.zip>
```

Subir directamente el archivo local site.zip y extraerlo automáticamente para crear un enlace de compartición de varios archivos

```sh
x hub share --file ./site.zip
```

Subir directamente un zip, establecer main.html como entrada y forzar la sobrescritura de una carpeta existente con el mismo nombre

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Uso

```sh
x hub share [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo en la nube (modo de referencia) |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | Listar todos los enlaces de compartición |
| [x hub share rm](#x-hub-share-rm) | Eliminar un enlace de compartición |
| [x hub share update](#x-hub-share-update) | Actualizar la configuración del enlace de compartición |


### x hub share ls

Listar todos los enlaces de compartición


- **Ejemplos**:

Listar todos los enlaces de compartición

```sh
x hub share ls
```

Listar todos los enlaces de compartición en formato JSON

```sh
x hub share ls --json
```

Listar los enlaces de compartición del espacio especificado

```sh
x hub share ls --space <name>
```

- **Uso**:

```sh
x hub share ls
```

### x hub share rm

Eliminar un enlace de compartición


- **Ejemplos**:

Eliminar el enlace de compartición &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Uso**:

```sh
x hub share rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de archivo |


### x hub share update

Actualizar la configuración del enlace de compartición


- **Ejemplos**:

Establecer que el enlace de compartición &lt;fileId&gt; requiere inicio de sesión

```sh
x hub share update --require-login <fileId>
```

Restablecer la expiración del enlace de compartición &lt;fileId&gt; a 1 hora

```sh
x hub share update --expires 3600 <fileId>
```

Establecer la contraseña de acceso del enlace de compartición &lt;fileId&gt;

```sh
x hub share update --password <password> <fileId>
```

Quitar la contraseña de acceso del enlace de compartición &lt;fileId&gt;

```sh
x hub share update --remove-password <fileId>
```

- **Uso**:

```sh
x hub share update <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de archivo |
