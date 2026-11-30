---
url: /es/mod/install.md
---
# x install

Instalador multiplataforma: consulta e instala software y habilidades, con selección interactiva, mejor coincidencia automática para CI/CD o salida estructurada para agentes de IA


::: tip x i es la abreviatura de x install: idéntico en todos los sentidos.
x i bun es lo mismo que x install bun.
:::

::: tip Ruta de exploración recomendada:
1. x install --ls: listar todo el software registrado (admite salida --tsv)
2. x install: sin argumentos, abre la interfaz interactiva de fzf para explorar todo el software y las habilidades
3. x install &lt;nombre&gt;: muestra todos los métodos de instalación del software; selecciónalo de forma interactiva
4. x install &lt;prefijo&gt;/&lt;nombre&gt;: omite la selección usando el prefijo (p. ej. brew/jq, best/bun)
:::

::: tip Formato de prefijo: gestor_de_paquetes/software
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — gestor de paquetes del sistema

best/jq — seleccionar automáticamente el mejor método

skill/anthropics/pptx — habilidad general

clawhub/skill-vetter — habilidad de la plataforma clawhub.ai
:::

::: tip Instalación no interactiva (CI, scripts) con --best, --sys, --withtool:
x install --best bun — seleccionar automáticamente por prioridad

x install --sys bun — usar el gestor de paquetes del sistema

x install --withtool brew bun — usar el gestor de paquetes indicado

x install --best --priority brew,apt bun — prioridad personalizada

Los tres admiten instalación por lotes y --printcmd (imprimir sin ejecutar):

x install --best --printcmd bun vim
:::

::: tip Instala habilidades con el prefijo skill/ o clawhub/:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

De forma predeterminada, las habilidades se instalan en el entorno global. Para control de versiones o aislamiento de proyectos, usa x skill: https://x-cmd.com/mod/skill
:::

::: tip Flujo de trabajo para agentes de IA (Claude Code, OpenClaw, etc.):
1. x install --search &lt;palabra clave&gt; — búsqueda agregada en apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;software&gt; — ver los detalles y todos los métodos de instalación
3. x install --best --printcmd &lt;software&gt; — previsualizar el comando de instalación y luego ejecutarlo

La salida admite --json, --tsv, --csv.
:::

::: tip Sondeo del entorno para agentes de IA (Claude Code, OpenClaw, etc.):
x install --env — obtener información de plataforma, arquitectura y distribución

x install --available-tool — listar todos los gestores de paquetes admitidos

x install --available-tool --installed — mostrar solo los gestores de paquetes instalados

Ambos admiten salida --json, --tsv, --csv.
:::


## Ejemplos

Abrir la interfaz interactiva para buscar, explorar e instalar software y habilidades

```sh
x install
```

Seleccionar e instalar de forma interactiva bun y vim

```sh
x install bun vim
```

Instalar habilidades con el formato skill/* o clawhub/*

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

Seleccionar automáticamente el mejor método para instalar bun

```sh
x install --best bun
```

Instalar bun dando prioridad a brew y recurriendo a xpkg

```sh
x install --best --priority brew,xpkg bun
```

Instalar vim y bun con brew

```sh
x install --withtool brew vim bun
```

Previsualizar el mejor comando de instalación de bun sin ejecutarlo

```sh
x install --best --printcmd bun
```

Previsualizar el comando de instalación de bun con brew sin ejecutarlo

```sh
x install --withtool brew --printcmd bun
```

Imprimir información detallada y todos los métodos de instalación de bun

```sh
x install --printinfo bun
```

Emitir la información de bun en formato JSON para agentes de IA

```sh
x install --printinfo --json bun
```

Mostrar la ficha de proyecto más reciente de jq (popularidad, actividad reciente, scorecard)

```sh
x install --report jq
```

Mostrar a la vez los métodos de instalación y la ficha de proyecto de jq

```sh
x install --info jq
```

Buscar software y habilidades en varias fuentes

```sh
x install --search ppt
```

Imprimir información del entorno del sistema actual

```sh
x install --env
```

Listar todo el software registrado en el módulo install

```sh
x install --ls
```

Listar todos los gestores de paquetes admitidos en el entorno actual

```sh
x install --available-tool
```

Actualizar los archivos de recursos de x install

```sh
x install --update
```
## Introducción



install es un módulo que ayuda a instalar rápidamente todo tipo de software. Te permite encontrar con rapidez el comando de instalación adecuado para tu sistema actual y ejecutarlo para instalar el software.

Este módulo está pensado para simplificar la búsqueda de comandos de instalación, de modo que no tengas que rastrearlos entre páginas web complejas ni cambiar constantemente entre el navegador y el entorno de desarrollo, y así puedas concentrarte más en el desarrollo.



## Características principales


1. **Simple y claro**: da directamente el comando de instalación y la fuente del software, sin añadir información redundante.
2. **Rápido**: el comando de instalación se obtiene del paquete de recursos install preparado de antemano, no a través de la red. Por eso no dependes de la velocidad de la red.
3. **Completo**: para el software indicado se ofrecen tantas vías de instalación como sea posible, para cubrir el mayor número de escenarios de uso. Al mismo tiempo, el paquete de recursos install se mantiene y actualiza con regularidad.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x install --ls](/es/mod/install/--ls.md) | Listar todo el software admitido por el módulo install |
| [x install --report](/es/mod/install/--report.md) | Mostrar la instantánea más reciente de la ficha del proyecto (popularidad, actividad reciente, scorecard) de un software |
| [x install --info](/es/mod/install/--info.md) | Imprimir a la vez la receta de instalación y la ficha de proyecto de un software |
| [x install --fzf](/es/mod/install/--fzf.md) | Activar la interfaz interactiva de fzf para el módulo install |
| [x install --printinfo](/es/mod/install/--printinfo.md) | Imprimir información detallada y todos los métodos de instalación de un software (sin ejecutar) |
| [x install --printcmd](/es/mod/install/--printcmd.md) | Imprimir solo los comandos de instalación de un software (sin ejecutar) |
| [x install --available-tool](/es/mod/install/--available-tool.md) | Consultar los gestores de paquetes disponibles en el entorno actual |
| [x install --run](/es/mod/install/--run.md) | Ejecutar el comando de instalación para instalar el software (selección interactiva por defecto) |
| [x install --best](/es/mod/install/--best.md) | Seleccionar automáticamente el mejor método de instalación según la prioridad |
| [x install --sys](/es/mod/install/--sys.md) | Instalar con el gestor de paquetes del sistema (brew, apt, dnf, apk, etc.) |
| [x install --withtool](/es/mod/install/--withtool.md) | Instalar con un gestor de paquetes específico |
| [x install --search](/es/mod/install/--search.md) | [EXPERIMENTAL] Buscar software y habilidades en varias fuentes de paquetes y plataformas de habilidades |
| [x install --env](/es/mod/install/--env.md) | Imprimir información del entorno del sistema actual |
| [x install --update](/es/mod/install/--update.md) | Actualizar la información del índice |
