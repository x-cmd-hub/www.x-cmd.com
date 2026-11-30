---
url: /es/mod/uninstall.md
---
# x uninstall

Consulta rápidamente el software instalado en distintos sistemas operativos y desinstálalo.


::: tip
Actualmente, solo se admiten los siguientes gestores de paquetes: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## Ejemplos

Usar la aplicación interactiva para listar el software instalado y realizar la desinstalación

```sh
x uninstall
```

Desinstalar el bat instalado por brew

```sh
x uninstall brew bat
```

Desinstalar x-cmd

```sh
x uninstall self
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x uninstall ls](/es/mod/uninstall/ls.md) | Listar el software instalado mediante gestores de paquetes del sistema y de terceros |
| [x uninstall rm](/es/mod/uninstall/rm.md) | Desinstalar el software instalado por el gestor de paquetes especificado |
| [x uninstall self](/es/mod/uninstall/self.md) | Desinstalar x-cmd |
