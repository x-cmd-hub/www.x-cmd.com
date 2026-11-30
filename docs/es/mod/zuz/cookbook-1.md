---
url: /es/mod/zuz/cookbook-1.md
---

# x zuz (1) - Herramienta de compresión y extracción multiformato

## Empaquetar archivos o directorios en archivos comprimidos

En el uso diario, a menudo necesitamos empaquetar archivos o directorios en archivos comprimidos. Sin embargo, cada formato de compresión requiere una herramienta distinta, y el formato de los comandos de estas herramientas suele ser inconsistente.

Por eso `x-cmd` diseñó el módulo `x zuz`. Es una herramienta de compresión y extracción multiformato y multiplataforma, pensada para que ya no tengas que recordar un comando distinto para cada formato de compresión: un único comando sencillo resuelve todas las tareas.

`x z` es la forma abreviada del comando `x zuz compress`, que empaqueta los archivos o directorios indicados y genera un archivo comprimido en el formato que elijas.

::: tip
Usa el comando `x z` para comprimir
:::

- Por ejemplo, comprime el archivo `setup.log` en formato `zip`:

    ```sh
    x z log.zip setup.log
    ```

- Por ejemplo, empaqueta juntos el archivo `setup.log` y el directorio `bin/` en formato `tar.gz`:

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [image] Salida del comando x z al empaquetar archivos zip y tar.gz -->
![x z](/es/image/mod/zuz.1_1.webp)

Ya sea un solo archivo o varios archivos y directorios, el comando `x z` completa por ti la tarea de compresión correspondiente: no tienes que preocuparte de qué herramienta de compresión ni qué opciones de comando usar. Solo especifica el formato de compresión de destino y los archivos o directorios de origen.

## Ver los formatos de archivo comprimido admitidos

El módulo `x zuz` admite varios formatos de compresión, cubriendo las necesidades habituales de compresión y extracción. Puedes ver los formatos de compresión y extracción admitidos actualmente con el siguiente comando:

```sh
x zuz show
```

<!-- [image] Salida del comando x zuz show -->
![x zuz show](/es/image/mod/zuz.1_2.webp)

:::: ul
::: li **Formatos de compresión admitidos**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **Formatos de extracción admitidos**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## Listar el contenido de un archivo comprimido sin extraerlo

Para comprobar cómodamente el contenido de un archivo comprimido, verificar la integridad de los archivos o localizar rápido un archivo concreto, el módulo `x zuz` permite listar los archivos que hay dentro sin extraer todo el paquete.

Por ejemplo, para listar los archivos de los archivos comprimidos `log.zip` y `example.tar.gz`:

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [image] Salida del comando x zuz ls -->
![x zuz ls](/es/image/mod/zuz.1_3.webp)

---
[Más] Para saber más sobre el módulo zuz, visita x-cmd.com/mod/zuz
