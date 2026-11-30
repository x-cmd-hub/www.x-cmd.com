---
url: /es/start/startup-analysis.md
---

# Análisis del arranque

## Proceso de carga

x-cmd se instala en el directorio `$HOME/.x-cmd.root/`.

::::ol
:::li Carga del archivo de configuración del shell
El bash interactivo carga `$HOME/.bash_profile` o `$HOME/.bashrc`, que contiene:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # arrancar x-cmd.
```
:::

:::li Archivo de arranque X
`$HOME/.x-cmd.root/X` fija la versión y localiza el directorio del código:
- Fija la versión por defecto `___X_CMD_VERSION_DEFAULT=latest`
- Fija `___X_CMD_ROOT` para que apunte al directorio de instalación correspondiente a esa versión
:::

:::li Estructura de directorios por versión
- latest, alpha, beta, v1, etc. apuntan a directorios de versión de 8 dígitos hexadecimales
- El archivo X del directorio de código fuente carga el módulo xrc
- El número de versión hexadecimal lo genera el código núcleo y describe la versión con precisión
:::
::::

## Módulo xrc

El módulo xrc se encarga de la carga real de las funciones:

::::ul
:::li Carga base
Carga las funciones y el código necesarios
:::

:::li Carga de la configuración
Carga los archivos de configuración del usuario
:::

:::li Inicialización del entorno interactivo
- Carga las funciones de completado de comandos
- Configura los alias
- Carga y configura el módulo theme
:::
::::
