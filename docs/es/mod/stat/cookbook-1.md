---
url: /es/mod/stat/cookbook-1.md
---

# x stat - Visor avanzado de información de archivos

El comando `x stat` amplía el comando estándar `stat` y ofrece más funcionalidad: varios formatos de salida (JSON, CSV, TSV) y una interfaz de usuario interactiva (TUI). Te ayuda a consultar la información de los archivos de forma más cómoda y rápida.

## Inicio rápido

### Ver toda la información de los archivos del directorio actual

Con el comando `x stat` ves la información detallada de todos los archivos del directorio actual, mostrada por defecto en la TUI (Text User Interface):

```bash
x stat
```

**demo**

### Ver la información de un archivo concreto

Para ver la información de archivos concretos, solo tienes que pasar el nombre del archivo como argumento:

```bash
x stat testfile.txt
```

Esto muestra la información detallada del archivo `testfile.txt`.

### Distintos formatos de salida

`x stat` admite varios formatos de salida, lo que hace muy fácil importar los datos en otras herramientas o programas:

::::ul
:::li Formato JSON
Usa la opción `-j` o `--json` para la salida en formato JSON
```bash
x stat -j
```
:::

:::li Formato CSV
Usa la opción `-c` o `--csv` para la salida en formato CSV
```bash
x stat -c
```
:::

:::li Formato TSV
Usa la opción `-t` o `--tsv` para la salida en formato TSV
```bash
x stat -t
```
:::
::::

### Interfaz de usuario interactiva (TUI)

`x stat` muestra la información de los archivos por defecto en la TUI, lo que hace la consulta mucho más intuitiva. Puedes navegar por la información con las flechas del teclado y la barra espaciadora. Si quieres forzar la TUI, usa la opción `--app`:

```bash
x stat --app
```

::: tip
x stat admite varios formatos de salida para cubrir las necesidades de cada escenario
:::

## Más información

Visita nuestra página para saber más: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
