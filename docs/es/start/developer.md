---
url: /es/start/developer.md
---

# Introducción para desarrolladores

Para quien disfruta escribiendo scripts, el objetivo de x-cmd se resume en una frase:

> Cómo desplegar y ejecutar rápidamente en distintos entornos los scripts que escribimos.

## Problemas que hay que resolver

::::ol
:::li Descargar el script
:::

:::li Instalar las dependencias de ejecución
Descarga el entorno del lenguaje de scripting bajo demanda, dispara la instalación de las librerías de dependencia y lanza la ejecución
:::
::::

Si sigues con TypeScript/Node.js o Golang, sería bastante fácil. De hecho, la primera versión se escribió en TypeScript, implementando una funcionalidad similar a npx. Más tarde, por problemas de eficiencia en el arranque, se reescribió en Go. Hasta hace tres años empezamos a explorar posibles soluciones en bash y posix-shell. Tras tres años de exploración, x-cmd por fin tomó forma.

## Hoy x-cmd puede hacer prácticamente lo mismo que asdf

::::ul
:::li Cobertura funcional
Las funcionalidades de asdf (asdf = nvm + pyenv + sdkman + varios gestores de entornos de lenguaje)
:::

:::li Diferencias técnicas
asdf está escrito en bash, x-cmd usa posix-shell y awk, más compatibles. Como recién llegado, x-cmd tiene una carga y un tiempo de arranque mucho menores
:::

:::li Número de paquetes
Las herramientas instalables de asdf (800+) son algo más numerosas que las de x-cmd (500+). Para garantizar la estabilidad y la seguridad de las fuentes de descarga, x-cmd reempaqueta y publica por su cuenta la mayoría de las herramientas, lo cual supone bastante trabajo
:::

:::li Complementariedad de los ecosistemas
x-cmd ofrece un módulo asdf; los usuarios de asdf pueden usar el módulo asdf para acceder directamente al enorme ecosistema de asdf. asdf depende de git; cuando una instalación global de git no resulta práctica, x-cmd puede descargarlo e instalarlo automáticamente en el entorno local del usuario, siguiendo el principio de mínima invasión
:::
::::

## Mejoras para Git

::::ul
:::li Módulo git
Aporta mejoras a los comandos habituales del ámbito de git — por ejemplo, eliminar un archivo de un repositorio de forma permanente
:::

:::li Módulo gitconfig
Ofrece funcionalidades de configuración declarativa para proyectos
:::

:::li githook
Ofrece una funcionalidad similar a la de husky
:::

:::li Herramientas CLI
CLI ligeras pero muy interactivas para servicios habituales de git como [gh](/es/mod/gh.md), [gt](/es/mod/gt.md) y otras, implementadas en sh/awk
:::
::::

## AI/LLM

(pendiente de añadir)

## Mejoras para distintos sistemas de entornos de desarrollo

(pendiente de añadir)

## Acceso rápido a las CLI de los servicios en la nube

(pendiente de añadir)
