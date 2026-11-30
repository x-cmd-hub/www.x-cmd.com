---
url: /es/mod/brew.md
---
# x brew

Envoltorio mejorado del comando Homebrew para la gestión de paquetes en macOS y Linux.

Proporciona subcomandos convenientes para instalar y listar paquetes,

así como para gestionar espejos, proxies y analíticas.

## Ejemplos

Ejemplo: seleccionar el software a instalar mediante una aplicación TUI

```sh
x brew
```

Ejemplo: instalar varios paquetes con brew

```sh
x brew install curl wget git
```

Ejemplo: listar todos los paquetes instalados

```sh
x brew ls
```

Ejemplo: listar todos los casks de Homebrew instalables

```sh
x brew lr --casks
```

Ejemplo: configurar la fuente Tsinghua para Homebrew

```sh
x brew mirror set tuna
```

Ejemplo: desactivar las analíticas de brew para reducir los riesgos de privacidad

```sh
x brew analytics off
```
## Introducción



El módulo brew está pensado para mejorar la experiencia de Homebrew en la línea de comandos. Aporta funciones prácticas adicionales como cambiar las fuentes de descarga de Homebrew, configurar proxies y consultar los datos de descarga.



## Protege tu privacidad desactivando las analíticas de Homebrew



Por defecto, Homebrew [recopila datos de uso](https://docs.brew.sh/Analytics) (datos de instalación, desinstalación y actualización de software) para optimizar mejor la experiencia de instalación y uso del software. Recomendamos desactivar esta función para proteger tu privacidad.


```bash
x brew a off
```



## Funciones mejoradas


1. `x brew mirror` : Gestiona los espejos de Homebrew y te ayuda a cambiar entre espejos como Alibaba, Tsinghua y USTC.
2. `x brew proxy` : A diferencia de mirror, proxy sirve para configurar un proxy de Homebrew. Puedes definir un proxy global o uno que solo afecte a la sesión de shell actual.
3. `x brew analytics data` :
   - Obtiene los datos de descarga de software de las estadísticas oficiales de Homebrew a través del sitio [Homebrew Formulae](https://formulae.brew.sh/analytics/).
   - Los datos se pueden mostrar en formato JSON o CSV con los parámetros `--json|--csv`.
   - Por defecto abre la app CSV específica de x-cmd en formato TUI y presenta los datos en una tabla ordenada por volumen de descarga de forma descendente.
4. `x brew` | `x brew analytics` : También puedes usar directamente `x brew` o `x brew analytics` para seleccionar de forma interactiva las aplicaciones a instalar y ver los datos de descarga mediante una UI interactiva.

## Uso

```sh
x brew
```