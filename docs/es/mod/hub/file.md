---
url: /es/mod/hub/file.md
---
# x hub file

Gestión de archivos — subir, descargar y ver archivos en la nube

## Ejemplos

Listar todos los archivos de la carpeta &lt;path&gt; del usuario actual en la nube

```sh
x hub file ls <path>
```

Ver el contenido del archivo &lt;path&gt; del usuario &lt;username&gt; en la nube

```sh
x hub file cat [<username>:]<path>
```

Convertir el enlace https://example.com/example.txt en el archivo de la nube me:demo

```sh
x hub file link https://example.com/example.txt demo
```

Subir el archivo local &lt;local path&gt; a la nube &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | Listar todos los archivos o directorios de la carpeta especificada del usuario actual en la nube, por defecto es el directorio raíz |
| [x hub file ll](#x-hub-file-ll) | Listar todos los archivos o directorios de la carpeta especificada de la nube del usuario actual y mostrar los metadatos extendidos del archivo en forma de tabla. |
| [x hub file cat](#x-hub-file-cat) | Ver el contenido del archivo de la nube |
| [x hub file put](#x-hub-file-put) | Subir un archivo a la nube, por defecto son archivos privados |
| [x hub file get](#x-hub-file-get) | Descargar archivos de la nube al equipo, por defecto se descargan al directorio actual |
| [x hub file link](#x-hub-file-link) | Convertir un enlace url en un archivo de la nube |
| [x hub file which](#x-hub-file-which) | Descargar e imprimir la ruta desde la caché local, caché predeterminada de 1 hora |
| [x hub file rm](#x-hub-file-rm) | Eliminar el archivo de la nube |
| [x hub file update](#x-hub-file-update) | Actualizando el archivo de la caché local. |


### x hub file ls

Listar todos los archivos o directorios de la carpeta especificada del usuario actual en la nube, por defecto es el directorio raíz


- **Ejemplos**:

Listar todos los archivos o directorios de la carpeta &lt;path&gt; del usuario actual en la nube

```sh
x hub file ls <path>
```

Listar recursivamente todos los archivos o directorios de la carpeta &lt;path&gt; del usuario actual en la nube y mostrar los metadatos extendidos del archivo en forma de tabla

```sh
x hub file ls -R -l <path>
```

Listar todos los archivos o directorios del directorio raíz del usuario actual en la nube y mostrar los metadatos extendidos del archivo en forma de tabla

```sh
x hub file ls -l
```

- **Uso**:

```sh
x hub file ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar la ruta de la carpeta |


### x hub file ll

Listar todos los archivos o directorios de la carpeta especificada de la nube del usuario actual y mostrar los metadatos extendidos del archivo en forma de tabla.


- **Uso**:

```sh
x hub file ll
```

### x hub file cat

Ver el contenido del archivo de la nube


- **Uso**:

```sh
x hub file cat <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |


### x hub file put

Subir un archivo a la nube, por defecto son archivos privados


- **Ejemplos**:

Subir el archivo local example.txt a la nube me:example.txt y establecerlo como archivo público

```sh
x hub file put --public example.txt
```

Subir el archivo local example.txt a la nube me:demo/example.txt

```sh
x hub file put example.txt demo/
```

Subir el archivo local example.txt a la nube me:demo

```sh
x hub file put example.txt demo
```

- **Uso**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo local |
| `#2` | Ruta del archivo en la nube |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--force`, `-f` | Forzar la subida, incluso si el archivo ya existe |
| `--public` | Establecer como archivo público |


### x hub file get

Descargar archivos de la nube al equipo, por defecto se descargan al directorio actual


- **Ejemplos**:

Descargar el archivo de la nube me:demo/example.txt al archivo local example.txt, cuando no se especifica una ruta local, por defecto es el directorio actual

```sh
x hub file download demo/example.txt
```

Descargar el archivo de la nube me:demo/example.txt al archivo local example.txt

```sh
x hub file download demo/example.txt example.txt
```

Descargar el archivo de la nube me:demo/example.txt al archivo local /tmp/example.txt, si el archivo local ya existe, se sobrescribirá

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Uso**:

```sh
x hub file get|download <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo en la nube |
| `#2` | Ruta del archivo local |


### x hub file link

Convertir un enlace url en un archivo de la nube


- **Ejemplos**:

Convertir el enlace https://example.com/example.txt en el archivo de la nube me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Uso**:

```sh
x hub file link <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar el enlace url (admite http/https)<br>`http://` &#124; `https://` |
| `#2` | Especificar la ruta del archivo en la nube |


### x hub file which

Descargar e imprimir la ruta desde la caché local, caché predeterminada de 1 hora


- **Uso**:

```sh
x hub file which <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Eliminar el archivo de la nube


- **Uso**:

```sh
x hub file rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` |  |


### x hub file update

Actualizando el archivo de la caché local.


- **Uso**:

```sh
x hub file update <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de archivo que se debe actualizar. |
