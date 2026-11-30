---
url: /es/mod/tmp.md
---
# x tmp

Herramienta multiplataforma de gestión de archivos y directorios temporales.

Admite obtener rutas temporales, crear archivos/directorios temporales y definir la raíz temporal.

Reconoce automáticamente el directorio temporal del sistema ($TMPDIR), garantizando la compatibilidad multiplataforma.


::: tip Usa la variable de entorno $TMPDIR del sistema como directorio temporal predeterminado.
Usa `x tmp root set <path>` para definir una raíz temporal personalizada.

Usa `x tmp root` o `x tmp root get` para ver la configuración actual.



**Para desarrolladores**: Los subcomandos con sufijo `_` (path_, mkdir_, mkfile_, root_) son versiones internas

de alto rendimiento que guardan el resultado en la variable `x_` en lugar de en stdout,

adecuadas para reutilizar en scripts. No ofrecen soporte de ayuda ni completado para minimizar la sobrecarga.
:::


## Ejemplos

Ejemplo: obtener la ruta del directorio temporal del sistema

```sh
x tmp path
```

Ejemplo: obtener la ruta temporal completa de una subruta

```sh
x tmp path myapp/logs
```

Ejemplo: ver la raíz temporal actual (get por defecto)

```sh
x tmp root
```

Ejemplo: obtener el directorio raíz temporal actual

```sh
x tmp root get
```

Ejemplo: definir un directorio raíz temporal personalizado

```sh
x tmp root set /var/tmp
```

Ejemplo: crear un subdirectorio en el directorio temporal

```sh
x tmp mkdir mydir
```

Ejemplo: crear un directorio temporal con sufijo aleatorio

```sh
x tmp mkdir --prefix myapp
```

Ejemplo: crear un archivo vacío en el directorio temporal

```sh
x tmp mkfile myfile.txt
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tmp path](/es/mod/tmp/path.md) | Obtener la ruta del directorio temporal, opcionalmente con una subruta |
| [x tmp mkfile](/es/mod/tmp/mkfile.md) | Crear un archivo vacío en el directorio temporal |
| [x tmp mkdir](/es/mod/tmp/mkdir.md) | Crear un subdirectorio temporal, usa --prefix para un sufijo aleatorio |
| [x tmp root](/es/mod/tmp/root.md) | Gestión del directorio raíz temporal (predeterminado: get) |
