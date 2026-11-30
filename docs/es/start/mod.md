---
url: /es/start/mod.md
---

# Módulos en X-CMD

Cada función de X-CMD se empaqueta como un <u>módulo</u> en código shell/awk:

- Los módulos se cargan **bajo demanda**, salvo los módulos núcleo
- Implementados principalmente en POSIX Shell para funcionar con ligereza
- Las funciones que exigen rendimiento usan envoltorios de shell sobre binarios de código abierto

Invoca los módulos directamente con `x <module-name>`. Los módulos habituales también ofrecen llamadas directas a funciones.

::::ul
:::li Compresión y descompresión: módulo zuz
- `x z` invoca `x zuz z` para comprimir archivos según su extensión
- `x uz` extrae archivos de cualquier formato
- [=> documentación de zuz](/es/mod/zuz.md)
:::

:::li cd mejorado: módulo cd
- Una versión mejorada de cd, similar a autojump y z
- `cd` invoca `x cd` para navegar por los directorios con flexibilidad
- Definir un alias: `alias c='x cd'`
- [=> documentación de cd](/es/mod/cd.md)
:::

:::li Cambio de tema: módulo theme
`x theme` para elegir temas, compatible con bash/zsh/dash/ash
- [documentación del módulo theme](/es/mod/theme.md)
- [inicio rápido de temas](/es/theme/.md)
:::

:::li Gestión del entorno: módulo env
Combina nvm + pyenv + sdkman + direnv. Funcionalidad similar a asdf pero con una implementación interna distinta
- [documentación del módulo env](/es/mod/env.md)
:::

:::li Gestión del espacio de trabajo: módulo ws
Ofrece gestión de entornos de <sup>espacio de trabajo</sup> con variables de entorno personalizables y módulos de script dedicados
- [documentación del módulo ws](/es/mod/ws.md)
:::
::::

## Módulos núcleo: env y pkg

X-CMD ofrece descarga, uso y gestión de cadenas de herramientas con varias versiones:

- **env**: Implementa la gestión del entorno
- **pkg**: Módulo envoltura fácil de usar

X-CMD no es un gestor de paquetes completo. Sus objetivos principales son:

1. Proporcionar runtimes de desarrollo para desplegar scripts rápidamente (sin sudo, sin instalación manual)
2. Proporcionar las herramientas habituales sin necesidad de privilegios sudo
3. Las herramientas son multiplataforma para facilitar los scripts multiplataforma

- [documentación del módulo env](/es/mod/env.md)
- [lista de pkg](/es/pkg/.md)

## Patrones de uso de software

::::ol
:::li Uso temporal
`x <software-name>` descarga y se ejecuta bajo demanda, **modo sin instalación**
- El software solo se puede invocar con `x <software-name>`
- Es rápido y no contamina el entorno del usuario
:::

:::li Instalación en el entorno actual
`x env try jq` instala jq en el entorno actual
- Se puede invocar directamente con `jq`
- Modifica las variables de entorno del shell actual sin afectar a otros shells
:::

:::li Instalación global
`x env use jq` para la instalación global
- Los binarios se añaden al directorio bin de x-cmd
- Se añaden automáticamente a `$PATH`, disponibles en todos los shells
:::
::::

::: warning Excepciones de variables de entorno
Algunas herramientas necesitan variables de entorno adicionales tras la instalación, como las versiones antiguas de Java que requieren `JAVA_HOME`.

- Las variables de entorno se cargan solo en el shell actual y en los shells recién iniciados
- Los demás shells necesitan reiniciarse o usar `x env boot java`
:::

## Más módulos

La [=> lista de módulos](/es/mod/.md) contiene los módulos estables y de uso habitual. Los módulos no listados también están disponibles, pero su documentación está pendiente y sus funciones pueden cambiar.

## FAQ

:::details ¿Cuándo se publicarán los módulos en desarrollo? {open}

Actualmente hay unos 200 módulos en desarrollo. Debido a los recursos limitados, solo se publican los módulos esenciales.
:::

:::details ¿Cómo puedo apoyar el trabajo de x-cmd? {open}

- [x-cmd hub](https://hub.x-cmd.com) / [inicio rápido del hub](/es/start/hub.md)
- [programa de patrocinio de x-cmd](/es/support.md)
:::
