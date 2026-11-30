---
url: /es/mod/ls/cookbook-1.md
---

# x ls - Ver el contenido de un directorio o de un archivo comprimido

## Ver el contenido del directorio actual

`x ls` ofrece una aplicación interactiva que te ayuda a ver rápidamente el contenido del directorio actual o de una ruta concreta, algo especialmente útil cuando durante la depuración necesitas revisar el contenido de los directorios una y otra vez.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/es/image/mod/ls.1_1.webp)

![x ls (2)](/es/image/mod/ls.1_2.webp)

En la aplicación interactiva:
- Puedes cambiar de directorio rápidamente con atajos de teclado y ver los archivos junto con su información básica.
- Tras seleccionar un archivo o un directorio y pulsar Enter, se ofrece un menú de operaciones rápidas para el siguiente paso, como cambiar de directorio o borrar archivos.

## Ver el contenido de los directorios del PATH

En algunos casos puede que necesites ver los directorios que tu sistema incorpora mediante la variable de entorno PATH, para analizar la configuración de las variables de entorno o comprobar si los comandos se ejecutan correctamente.

Ejecuta el siguiente comando para abrir una aplicación interactiva que muestra los directorios que aporta la variable de entorno PATH y su contenido.

```sh
x ls :path
```

![x ls :path](/es/image/mod/ls.1_3.webp)

## Ver el contenido de los archivos comprimidos

`x ls` también permite listar rápidamente la estructura de un archivo comprimido sin extraerlo, útil cuando necesitas revisar su contenido o confirmar que los archivos comprimidos son válidos.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/es/image/mod/ls.1_4.webp)

::: tip
Admite formatos de archivo comprimido habituales como .zip, .tar.gz
:::

---
[Más] Para saber más sobre el módulo ls, visita el sitio oficial de x-cmd - x-cmd.com/mod/ls
