---
url: /es/start/shell.md
---

# Modos de ejecución de X-CMD en shells POSIX y no POSIX

🎯 Este documento describe cómo se ejecuta x-cmd en shells como `dash`, `bash`, `zsh`, `fish`, `nushell` y `elvish`.

## Shell POSIX

x-cmd usa una sintaxis de shell compatible con POSIX para ejecutarse de la forma más ligera y eficiente posible en la mayoría de los sistemas.

:::tip Sobre el estándar POSIX
Este documento usa la distinción entre Shell POSIX y Shell no POSIX como una explicación fácil de entender para los usuarios, sin entrar en los detalles de las especificaciones del estándar POSIX.
:::

Durante el desarrollo, x-cmd busca aprovechar las similitudes que comparten las implementaciones de shell POSIX más extendidas. Por ejemplo, la palabra clave `local`, aunque no forma parte del estándar POSIX, está admitida por casi todos los shells POSIX salvo `KSH AJM 93` (una variante de ksh). Por eso, para mejorar la capacidad de ingeniería y la eficiencia en tiempo de ejecución, x-cmd usa `local` de forma extendida y descarta la posibilidad de ejecutarse como biblioteca en KSH AJM 93.

## Dos modos de ejecución

::::ul
:::li Modo de función de biblioteca
Ejecuta x-cmd directamente como funciones dentro del shell.

**Ventajas:**
- **Arranque con poca sobrecarga**: el código de x-cmd se ejecuta directamente en el proceso del shell actual, sin lanzar procesos adicionales
- **Compartir estado es cómodo**: los cambios que hacen los módulos de aplicación de x-cmd se pasan directamente mediante variables del shell, sin necesidad de comunicación entre procesos
:::

:::li Modo de comando externo
Arranca un `Shell POSIX` como entorno de ejecución para usar x-cmd.

En los `shells no POSIX`, como no pueden ejecutar directamente el código de x-cmd, se recurre al shell del sistema para invocar x-cmd como comando externo.

**Experiencia real:**
- El shell del sistema (/bin/sh) arranca y se ejecuta muy rápido. x-cmd está organizado con una carga perezosa estricta, lo que da una latencia mínima
- La mayoría de los casos de uso de x-cmd son aplicaciones TUI (como `x ollama`, `x gh`, `x ls`), que funcionan por completo en modo de comando externo
- Comparada con la latencia de red, la sobrecarga de arranque del proceso es despreciable
:::
::::

## Shell POSIX -- Modo de función de biblioteca por defecto

En bash, dash, ash y zsh, x-cmd se ejecuta en **modo de función de biblioteca** por defecto.

::::ul
:::li Bash
`Bash` es el `Shell POSIX` más común, ampliamente usado en entornos Linux y similares a Unix.

**Bash 4/5**
- Las principales distribuciones de Linux y WSL ofrecen Bash 4 o Bash 5 por defecto
- `Git for Windows` usa Bash 5 por defecto desde 2023
- El Bash del ecosistema `cosmo` también es Bash 5

**Bash 3**
- El `/bin/sh` por defecto de MacOS sigue basándose en Bash 3. Por las restricciones de la licencia GPLv3, es poco probable que se actualice pronto
- x-cmd ha hecho en el código los correspondientes apaños y adaptaciones
:::

:::li Zsh
Tanto MacOS como Kali Linux vienen con `zsh` como shell de inicio de sesión por defecto, con capacidades interactivas potentes y funciones de extensión ricas.

zsh se comporta de forma distinta a bash, ash y dash en varios aspectos. x-cmd se adapta a esas diferencias aprovechando sus fortalezas y evitando sus debilidades.
:::

:::li Dash
Debian y sus distribuciones derivadas (Ubuntu, Kali, Manjaro, etc.) usan `dash` como `/bin/sh` por defecto. dash es un shell ligero típico que se ejecuta muy rápido, pero le faltan algunas funciones avanzadas.
:::

:::li Ash
El shell por defecto de `BusyBox` y `Alpine`, muy usado en Docker y en distribuciones ligeras de Linux. Es el shell preferido para sistemas Linux mínimos.
:::
::::

## Shell no POSIX -- Modo de comando externo por defecto

x-cmd admite los siguientes shells en **modo de comando externo**, con los ajustes que requiere el diseño de cada uno:

::::ul
:::li [nushell](/es/start/nushell.md)
Usa un diseño de tuberías dirigido por los datos, con una excelente capacidad de procesamiento de datos que encaja muy bien con la filosofía de flujo de datos de x-cmd.
:::
:::li [elvish](/es/start/elvish.md)
Un shell funcional con sintaxis al estilo de `Lisp`, único e innovador.
:::
:::li [xonsh](/es/start/xonsh.md)
Un shell que combina la sintaxis de Python, con lo que ofrece tanto las características de un shell como la ejecución directa de código Python.
:::
:::li [fish](/es/start/fish.md)
Excelentes decisiones de diseño, con completados ricos y una experiencia interactiva eficiente de serie.
:::
:::li [tcsh](/es/start/tcsh.md)
El shell de inicio de sesión por defecto de FreeBSD, con un procesamiento del flujo de datos basado en palabras.
:::
:::li [powershell](/es/start/powershell.md)
El shell preinstalado de Windows, con soporte para pasar objetos por tuberías. Consulta los [módulos](/es/mod/.md)
:::
::::

## FAQ

:::details Estado de soporte de Ksh {open}
x-cmd tiene un soporte limitado de Ksh (KornShell), en particular de PD Ksh (el shell por defecto de OpenBSD).

- Como Ksh 93 no admite la palabra clave `local`, los problemas de compatibilidad afectan bastante al código, así que no es una prioridad a corto plazo
- KSH AJM 93u tiene problemas de ámbito de variables en funciones, por lo que es poco probable que se admita el modo de biblioteca, aunque la compatibilidad en modo de comando externo es posible
- OpenBSD no se ha probado a fondo y el sistema PKG no se ha portado a OpenBSD ni a FreeBSD, así que la adaptación a PD Ksh no está priorizada ahora mismo

Si tienes necesidades, [envía una incidencia o un correo de retorno](/es/start/community.md).
:::
