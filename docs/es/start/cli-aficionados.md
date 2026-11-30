---
url: /es/start/cli-aficionados.md
---

# Sobre x-cmd

`x-cmd` (se pronuncia "x command") es un **conjunto de herramientas de línea de comandos y una biblioteca** escritos en `POSIX shell`, pensados para ayudar a los usuarios a completar tareas de forma más eficiente y cómoda en la línea de comandos.

`x-cmd` organiza el código internamente como [mod (módulos)](/es/mod/.md), y llama desde fuera a distintos módulos funcionales mediante comandos `x <mod>`, como [`x ip`](/es/mod/ip.md) para invocar la funcionalidad relacionada con la información de IP.

## Módulos principales

::::ul
:::li Optimizar las herramientas de línea de comandos tradicionales
Envuelve las herramientas tradicionales para que resulten más fáciles de usar y ofrezcan una salida más legible, como [`x ping`](/es/mod/ping.md), [`x cd`](/es/mod/cd.md), [`x apt`](/es/mod/apt.md), [`x git`](/es/mod/git.md)
:::

:::li Gestor de paquetes
Un [gestor de paquetes](/es/pkg/get-started.md) que funciona sin privilegios de `root`, implementado en `POSIX shell` y `awk`, que obtiene y usa de forma ligera y segura herramientas de software de código abierto de terceros (como [`node`](/es/pkg/node.md), [`fzf`](/es/pkg/fzf.md), [`nvim`](/es/pkg/nvim.md))
:::

:::li CLI de scripts ligera
Integra las funciones de línea de comandos más habituales y las ofrece de forma más ligera y eficiente, como [`x theme`](/es/mod/theme.md), [`x tldr`](/es/mod/tldr.md), [`x ws`](/es/mod/ws.md), [`x openai`](/es/mod/openai.md)
:::
::::

## Como conjunto de herramientas de línea de comandos

En los escenarios interactivos de la línea de comandos, `x-cmd` es el "Guante de Infinidad" del "universo de la línea de comandos", y los módulos son las distintas "Gemas del Infinidad":

::::ul
:::li x theme
Embellece la línea de comandos y ofrece más de 130 temas de prompt, funciones `symbol`, funciones `emoji` y funcionalidad `transient`

![x theme](/es/image/start/other-theme.webp)
:::

:::li x advise
Completa los comandos parciales y, con la tecla `Tab`, obtienes los elementos de completado del comando y las sugerencias correspondientes

![x advise](/es/image/start/other-advise.en.webp)
:::

:::li x install / x pkg
Descarga e instala herramientas de software de terceros y ofrece métodos de instalación para 1000 herramientas de software

![x install](/es/image/start/other-install.en.webp)
:::

:::li Módulos de IA
`x openai` y otros módulos tienen capacidades de acceso a `openai` y a otros `LLM`, por ejemplo para usar servicios de `ChatGPT` en la línea de comandos

![@gpt](/es/image/start/other-gpt.en.webp)
:::
::::

## Como biblioteca de herramientas de shell

`x-cmd` puede usarse como una biblioteca de herramientas de `POSIX shell`, y aporta funcionalidades importantes que al scripting moderno le faltan a menudo:

- Usa los módulos `x jq` y `x yq` para descargar automáticamente `jq` y `yq`, y procesar datos json/yml obtenidos de APIs web con el mínimo impacto en el entorno
- Usa los componentes de Terminal UI interactivos que ofrece el módulo `x ui` para mejorar la experiencia de interacción de los scripts con las mínimas dependencias

::: warning No se recomienda usarla como biblioteca antes de v1
- **El foco actual del desarrollo son los módulos de aplicación**. Está previsto acumular rápidamente experiencia práctica con los módulos de aplicación, aclarar los requisitos y el equilibrio de los elementos de diseño, y pulir de forma continua la interfaz y el diseño de `x-cmd` como biblioteca
- **No se garantiza la compatibilidad hacia adelante antes de v1**. Aunque intentamos mantener la compatibilidad hacia adelante de los módulos ya documentados como públicos, en última instancia, por la simplicidad de v1 y la experiencia del usuario, las interfaces de la biblioteca se irán reduciendo y ajustando
- Todavía se está explorando el mejor modo de invocar las funciones de biblioteca en distintos `POSIX shell`, con ajustes equilibrados según el rendimiento, el rendimiento del hardware actual de moda, los escenarios de uso y otros factores
:::

## x-cmd y los comandos nativos

Para las herramientas de línea de comandos tradicionales y los comandos nativos (como `ping`), los módulos correspondientes de `x-cmd` no son sustitutos sino **mejoras**, como Iron Man y Tony:

- Los módulos de `x-cmd` se centran en mejorar la experiencia de uso de las funciones más habituales de los comandos nativos (en torno al 20 %), sin encapsular (ni necesidad de hacerlo) toda la funcionalidad de los comandos nativos
- Los comandos nativos instalados en el sistema suelen dar prioridad a la **estabilidad**; los módulos de `x-cmd` priorizan más ofrecer una **interacción y experiencia de uso** cómoda
- Para las funcionalidades que no resulta cómodo integrar en los comandos nativos, `x-cmd` puede aprovechar las ventajas de los scripts de `shell` para descargar herramientas de software de terceros bajo demanda y ampliar sus funcionalidades

Tomando el módulo `x docker` como ejemplo:
- El comando `x docker` puede ejecutar todos los subcomandos de `docker`; las mejoras del módulo se centran sobre todo en imágenes, contenedores, redes y logs, entre otras funciones habituales
- `x docker` ofrece mejoras de visualización más ricas, por ejemplo `x docker ps` permite ver y gestionar los contenedores `docker` mediante una APP interactiva en la línea de comandos
- Los comandos habituales tienen alias más cortos; por ejemplo, `x docker` se puede abreviar como `xd` y `x docker image` como `xd img`

## Seguridad y privacidad

::::ul
:::li Transparencia del código
Implementado en `shell` y `awk`, cada línea de código se puede revisar y verificar
:::

:::li Fuentes de paquetes fiables
Los paquetes del sistema pkg son confirmados por el equipo de `x-cmd` a partir de fuentes oficiales, y se reempaquetan para minimizar cualquier posible problema de seguridad
:::

:::li Prioridad al sandbox de contenedores
Se prioriza aislar aplicaciones y servicios en entornos de sandbox para reducir el riesgo y mejorar la seguridad
:::

:::li Control de permisos seguro
Se priorizan tecnologías con mecanismos de control de permisos integrados, como `Deno` y `WASM`, para garantizar la seguridad del entorno de ejecución
:::

:::li Minimización del intercambio de datos
Los servicios diseñados solo usan y comparten la información absolutamente necesaria al recoger, transmitir y procesar datos. Por ejemplo, al usar servicios de consulta de direcciones MAC, solo se suben las diez primeras cifras de la dirección MAC del dispositivo
:::
::::

## Para terminar

El equipo de `x-cmd`, guiado por la filosofía de `Unix`, quiere hacer de `x-cmd` una colección de herramientas segura, transparente, potente e interesante.

`x-cmd` empezó con `bash`, tomó forma con `shawk` y se mezcla con los ecosistemas de scripting modernos, las herramientas binarias de código abierto, los servicios en la nube y la IA/LLM. Sobre la base de los entornos `Unix/POSIX`, `x-cmd` acabará siendo el Guante de Infinidad de los desarrolladores libres del código abierto: reuniendo la sabiduría colectiva en la palma de la mano, despejando obstáculos a la imaginación y la creatividad, y abriendo posibilidades infinitas.

- Instalación rápida: `eval "$(curl https://get.x-cmd.com)"`
- Guía de instalación más detallada: [start/install](/es/start/.md)
- Nos encantaría que le dieras una estrella en `Github` o que recomendases `x-cmd` a tus amigos
