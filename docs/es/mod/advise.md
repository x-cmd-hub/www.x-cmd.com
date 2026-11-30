---
url: /es/mod/advise.md
---
# x advise

A través de advise jso, ofrece sugerencias para el comando actual (finalización, ayuda ...)


::: tip
En una terminal interactiva (zsh &gt; 5.0 o bash), se puede usar Tab para obtener la información de finalización
:::

::: tip Al establecer la variable `___X_CMD_ADVISE_DISABLE` en 1, se deshabilita la función de finalización de comandos de advise.
La variable `___X_CMD_ADVISE_WITHOUT_DESC` established en 1 controla que no se muestren las descripciones durante la finalización automática

La variable `___X_CMD_LANG` controla el idioma mostrado en la finalización automática (zh o en)
:::

::: tip
Cuando la variable `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` está establecida en 1, configurar x-cmd en un entorno de SHELL NO POSIX (elv, fish, nu, onsh, tcsh) activa la inyección de advise.
:::


## Ejemplos

Ejemplo: ver la especificación de advise (inicio rápido de IA)

```sh
x advise spec
```

Ejemplo: listar los archivos advise jso cargados

```sh
x advise ls
```

Ejemplo: ver el contenido advise jso de tldr

```sh
x advise cat tldr
```

Ejemplo: cargar la configuración de finalización para un comando

```sh
x advise init tldr tldr/advise.jso
```

Ejemplo: actualizar todos los paquetes de finalización

```sh
x advise man update all
```

Ejemplo: usar Carapace como herramienta externa de finalización

```sh
x advise addon use carapace
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x advise ls](/es/mod/advise/ls.md) | Mostrar todos los archivos advise jso disponibles |
| [x advise rm](/es/mod/advise/rm.md) | Eliminar los archivos advise jso indicados que se han cargado; vacío elimina todos por defecto |
| [x advise which](/es/mod/advise/which.md) | Devuelve la ruta correspondiente al archivo advise jso cargado |
| [x advise cat](/es/mod/advise/cat.md) | Muestra el archivo advise jso especificado. |
| [x advise init](/es/mod/advise/init.md) | Cargar la finalización de comandos mediante el archivo advise jso |
| [x advise addon](/es/mod/advise/addon.md) | Elegir si se usan herramientas externas para la finalización de comandos |
| [x advise spec](/es/mod/advise/spec.md) | Mostrar la documentación de la especificación de advise |
| [x advise man](/es/mod/advise/man.md) | Gestionar los archivos advise jso de x-cmd/advise y bash/zsh-completion |
| [x advise autoload](/es/mod/advise/autoload.md) | Gestionar el modo de carga automática de la finalización de comandos de x-cmd |
