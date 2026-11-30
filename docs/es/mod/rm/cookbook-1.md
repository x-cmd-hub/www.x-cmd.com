---
url: /es/mod/rm/cookbook-1.md
---

# x rm - Borrado de archivos más seguro y flexible

El comando `rm` es una herramienta fundamental de los sistemas Linux/Unix para borrar archivos y directorios. Sin embargo, una vez ejecutado, con el comando `rm` nativo los datos suelen ser muy difíciles de recuperar, así que conviene operar con sumo cuidado. El módulo `rm` de `x-cmd` mejora el comando `rm` nativo y ofrece un borrado de archivos más seguro y flexible, especialmente adecuado para escenarios con requisitos más altos de seguridad de datos.

## Funciones principales

::::ul
:::li Filtrado de archivos vacíos (`x rm -e`)
La opción `x rm -e` o `x rm --empty` te permite borrar solo archivos vacíos (archivos de 0 bytes). Resulta muy útil en situaciones como limpiar archivos temporales y de registro, evitando borrar sin querer datos importantes. Puedes combinarla con otras opciones de `rm`; por ejemplo, `x rm -e -r /tmp/logs` borrará recursivamente todos los archivos vacíos y los directorios vacíos que hay bajo `/tmp/logs`.
:::

:::li Modo pipe (`x rm -` o `x rm --pipe`)
`x rm -` o `x rm --pipe` activa el modo pipe, que te permite leer desde la entrada estándar (stdin) la lista de archivos que se deben borrar. Así, `x rm` se puede combinar con otros comandos para operaciones de borrado por lotes más complejas. Por ejemplo, `find . -name "*.bak" | x rm -` borra todos los archivos que terminan en `.bak` del directorio actual. En modo pipe, `x rm` divide la entrada por líneas y trata cada línea como una ruta de archivo.
:::

:::li Compatibilidad total con el comando `rm` nativo
`x rm` es totalmente compatible con todos los comandos y opciones del `rm` nativo, así que puedes usar `x rm` igual que el `rm` nativo. Por ejemplo, `x rm -r /path/to/directory` tiene el mismo efecto que `rm -r /path/to/directory`.
:::
::::

## Ejemplos de uso detallado

1.  **Borrar un solo archivo**:

    ```bash
    x rm file.txt
    ```

    Esto borrará el archivo llamado `file.txt`.

2.  **Borrar varios archivos**:

    ```bash
    x rm file1.txt file2.txt file3.txt
    ```

    Esto borrará los tres archivos `file1.txt`, `file2.txt` y `file3.txt`.

3.  **Borrar un directorio y su contenido recursivamente**:

    ```bash
    x rm -r directory
    ```

    Esto borrará el directorio llamado `directory` con todos sus subdirectorios y archivos.

4.  **Forzar el borrado de un archivo sin pedir confirmación**:

    ```bash
    x rm -f file.txt
    ```

    Esto forzará el borrado de `file.txt`, aunque el archivo sea de solo lectura, sin mostrar ningún aviso.

5.  **Borrar solo archivos vacíos**:

    ```bash
    x rm -e file1.txt file2.txt
    ```

    Esto borrará `file1.txt` y `file2.txt` si están vacíos; si no lo están, no se borrarán.
    Si file1.txt no existe, se emitirá un aviso: `rm:warn "File not found -> file1.txt`

6.  **Leer la lista de archivos desde la entrada estándar y borrarlos**:

    ```bash
    echo "file1.txt\nfile2.txt" | x rm -
    ```

    Esto borrará los dos archivos `file1.txt` y `file2.txt`.

7.  **Combinar con el comando `find` para borrar archivos concretos**:

    ```bash
    find . -name "*.log" -print0 | x args -0 x rm -f --
    ```
    O, más sencillamente
    ```bash
    find . -name "*.log" | x rm --pipe
    ```

    Esto borrará todos los archivos que terminan en `.log` del directorio actual.

8.  **Borrar una gran cantidad de archivos (optimizado)**
    ```bash
    find . -name "*.log" | x rm -
    ```
    Al borrar una gran cantidad de archivos, usar el modo pipe evita el problema de que los argumentos de la línea de comandos sean demasiado largos. Internamente, `x rm` está optimizado para procesar las listas de archivos de entrada por lotes.

## Preguntas frecuentes

::::ul
:::li ¿Cuál es la diferencia entre `x rm` y el `rm` nativo?
`x rm` es una versión mejorada de `rm` que añade sobre todo soporte para el filtrado de archivos vacíos y el modo pipe, manteniendo la compatibilidad total con todas las funciones del `rm` nativo.
:::

:::li ¿Admite `x rm` la función de papelera?
`x rm` no ofrece por sí mismo la función de papelera. Si necesitas una papelera, considera otras herramientas como `trash-cli`.
:::

:::li ¿Cómo evitar borrados accidentales?
- Usa `x rm -e` para borrar solo archivos vacíos.
- Revisa con cuidado la lista de archivos antes de ejecutar las operaciones de borrado.
- Haz copias de seguridad de los datos importantes con regularidad.
:::
::::

## Resumen

El módulo `rm` de `x-cmd` aumenta la seguridad y la flexibilidad del comando `rm` con funciones como el filtrado de archivos vacíos y el modo pipe. Ya sea para la gestión diaria de archivos o para escribir scripts complejos, `x rm` puede ser una herramienta más fiable y eficiente. Esperamos que esta guía te ayude a empezar rápido con `x rm` y a gestionar tus archivos de forma segura y eficiente.
