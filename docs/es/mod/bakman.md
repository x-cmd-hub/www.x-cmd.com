---
url: /es/mod/bakman.md
---
# x bakman

Herramienta sencilla de copia de seguridad y restauración de archivos.



Características:
- Crea automáticamente copias de seguridad con marca de tiempo
- Admite listar, restaurar y limpiar copias de seguridad
- Las copias se almacenan con la estructura de rutas original


::: tip Ubicación de las copias de seguridad: $___X_CMD_ROOT_DATA/bakman/
Formato de marca de tiempo: YYMMDD_HHMMSS
:::


## Ejemplos

Ejemplo: respaldar un solo archivo

```sh
x bakman backup /path/to/config.json
```

Ejemplo: respaldar por lotes varios archivos de configuración

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Ejemplo: listar todas las copias de seguridad

```sh
x bakman list
```

Ejemplo: listar todas las versiones de copia de seguridad de un archivo

```sh
x bakman list /path/to/config.json
```

Ejemplo: restaurar a la versión más reciente

```sh
x bakman restore /path/to/config.json
```

Ejemplo: restaurar a una versión específica

```sh
x bakman restore /path/to/config.json 260319_075050
```

Ejemplo: mostrar la ruta completa de la copia de seguridad más reciente

```sh
x bakman latest /path/to/config.json
```

Ejemplo: limpiar copias de seguridad antiguas, conservar las 5 más recientes (predeterminado)

```sh
x bakman clean /path/to/config.json
```

Ejemplo: número personalizado, conservar las 10 más recientes

```sh
x bakman clean /path/to/config.json 10
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bakman backup](/es/mod/bakman/backup.md) | Crear una copia de seguridad con marca de tiempo de archivo(s) |
| [x bakman restore](/es/mod/bakman/restore.md) | Restaurar archivo desde una copia de seguridad |
| [x bakman list](/es/mod/bakman/list.md) | Listar archivos de copia de seguridad |
| [x bakman clean](/es/mod/bakman/clean.md) | Limpiar copias de seguridad antiguas, conservando las N más recientes |
| [x bakman latest](/es/mod/bakman/latest.md) | Mostrar la ruta de la copia de seguridad más reciente de un archivo |
