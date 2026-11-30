---
url: /es/start/design.md
---

# Resumen del diseño de X-CMD

X-CMD es un conjunto modular de herramientas de línea de comandos escrito en **POSIX Shell** y **AWK**, optimizado para las exigencias de la era de la nube.
Incluye un [gestor de paquetes](/es/pkg/.md) que no requiere privilegios de root, lo que permite descargar bajo demanda e integrar herramientas binarias de código abierto para ampliar la funcionalidad y mejorar el rendimiento.

El objetivo de diseño de X-CMD: **ampliar las capacidades de la línea de comandos en lugar de reemplazar por completo las herramientas existentes**, logrando extensibilidad mediante una modularidad flexible.


## Mejoras de la funcionalidad principal


::::ul
:::li Comandos clásicos mejorados
Extensiones que envuelven los comandos POSIX más habituales:
- [`x uname`](/es/mod/uname.md) - Salida formateada para facilitar la lectura
- [`x cd`](/es/mod/cd.md) - [módulo cd](/es/mod/cd.md), cambio de directorio mejorado con salto rápido
:::
:::li Descarga de herramientas bajo demanda
El gestor de paquetes integrado cubre los escenarios más habituales:
- [`x jq`](/es/mod/jq.md) - Procesamiento interactivo de JSON combinado con [fzf](/es/pkg/fzf.md)
:::
:::li Acceso a servicios en la nube y a la IA
Acceso a servicios en la nube implementado mediante envoltorios de `curl`:
- [`x gh`](/es/mod/gh.md) - [módulo gh](/es/mod/gh.md), gestión de GitHub con una interfaz amigable
- [`x gl`](/es/mod/gl.md), [`x gt`](/es/mod/gt.md), [`x cb`](/es/mod/cb.md) - [módulo gl](/es/mod/gl.md), [módulo gt](/es/mod/gt.md), [módulo cb](/es/mod/cb.md) para GitLab, Gitee y Codeberg
- [`x tldr`](/es/mod/tldr.md) - [módulo tldr](/es/mod/tldr.md), consultas rápidas de ejemplos de comandos
- [`x openai`](/es/mod/openai.md), [`x gemini`](/es/mod/gemini.md) - [módulo openai](/es/mod/openai.md), [módulo gemini](/es/mod/gemini.md) para acceder a los LLM
:::
::::


## Caso práctico: el módulo tping

El [módulo tping](/es/mod/tping.md) es un ejemplo típico de la filosofía de diseño de X-CMD.

### Estructura del módulo
`tping` consta de tres partes:
1. **Recolección de datos (run)**: usa `curl` para obtener datos de conexión Telnet, gestiona los errores y admite descargas alternativas.
2. **Análisis de datos (parse)**: usa AWK para procesar los datos, unificar los formatos y garantizar la compatibilidad entre plataformas.
3. **Visualización de datos (vis)**: admite CSV, TSV, JSON, mapas de calor, gráficos de barras y otros formatos para que el usuario pueda analizarlos.

Detalle de la implementación: [código fuente de tping](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### ¿Es POSIX SHELL ineficiente? ¿Por qué usar shell/awk? ¿Por qué no desarrollar con Rust/Go?

Mucha gente cuestiona la eficiencia de shell/awk, pero en herramientas como `tping` los cuellos de botella están sobre todo en la velocidad de establecimiento de las conexiones de red, no en el procesamiento de datos. El volumen de datos que procesa awk suele ser pequeño y su sobrecarga de rendimiento es despreciable en los ordenadores modernos.

Frente a los lenguajes compilados, shell/awk tiene otras ventajas:

- Los binarios están limitados por la arquitectura del conjunto de instrucciones y las dependencias del sistema, y hay que distribuirlos para distintos sistemas, conjuntos de instrucciones y bibliotecas de dependencias, mientras que el código shell/awk se ejecuta en casi cualquier sistema.
- En las plataformas de despliegue de destino, el código en texto es más transparente que los binarios ejecutables: resulta más fácil de entender para el usuario, más fácil detectar manipulaciones y más fácil modificar parámetros, o incluso ajustar el comportamiento, cambiando el código sobre la marcha.

#### Por qué no usar JS/TS/Python y otros lenguajes de script

- **Baja tasa de preinstalación:** shell/awk suele venir con el sistema operativo, mientras que JavaScript/TypeScript/Python requieren una instalación adicional.
- **Tiempo de arranque largo:** los entornos de ejecución de estos tres tienen tiempos de arranque más largos que shell/awk, lo que puede convertirse en un cuello de botella en escenarios que exigen respuesta rápida.
- **Problemas de compatibilidad:** los entornos de ejecución de Python y JavaScript se llevan mal con las Linux basadas en musl.
- **Eficacia en el procesamiento de texto:** awk es muy eficiente procesando texto.


## Estrategia multilenguaje

El núcleo de X-CMD es Shell/AWK, pero no se limita a eso.
Para cada escenario, X-CMD elige el lenguaje de implementación más adecuado:
- Herramientas binarias: se descargan y ejecutan mediante [pkg](/es/pkg/.md).
- Escenarios complejos: la limpieza de HTML usa Deno (TypeScript) para garantizar corrección y eficiencia.
- Desarrollo de módulos: combina Shell/AWK con otros lenguajes, equilibrando rendimiento y mantenibilidad.

### Ejemplo
`x html clean` usa Deno porque:
- el procesamiento con expresiones regulares tiene límites.
- los volúmenes de datos HTML son grandes y requieren un procesamiento eficiente.
- Deno ofrece mejor seguridad en tiempo de ejecución.


## X-CMD como biblioteca de herramientas de shell: lo que les falta a los scripts de shell modernos

X-CMD es también una biblioteca moderna de herramientas de shell que ofrece:
- Capacidad de análisis de JSON/YAML.
- Componentes de interfaz de terminal.
- Una interfaz coherente para invocar comandos.

> Nota: antes de la v1 no se garantiza la estabilidad de la interfaz. Recomendamos centrarse en el uso de los módulos en lugar de depender directamente de la interfaz de la biblioteca.


## Principios de diseño

El diseño de módulos de X-CMD sigue tres principios:

::::ul
:::li Orientado a la interfaz
Experiencia de interacción con los comandos mejorada, como [`ps`](/es/mod/ps.md) o [`docker`](/es/mod/docker.md)
:::
:::li Orientado a la IA
LLM integrado que aporta una interacción inteligente, consulta [AI-LLM](/es/start/ai-llm.md)
:::
:::li Exploración continua
Optimizar continuamente los comandos y los módulos
:::
::::


## Componentes principales

### Gestor de paquetes ligero [pkg](/es/pkg/.md)
Admite la instalación de:
- Herramientas de CLI habituales (jq, busybox, ffmpeg, etc.)
- CLI moderna (yq, exa, bat, etc.)
- Diversos entornos de ejecución (python, node, java, etc.)
- Diversas aplicaciones y herramientas

Se han recopilado unas 570 herramientas que se actualizan de forma continua. Teniendo en cuenta el entorno de red en China, todos los recursos se alojan tanto en regiones de China como internacionales para que la experiencia del usuario sea homogénea.

### Servicios en la nube y CLI de IA

::::ul
:::li CLI para plataformas Git
- [`gh`](/es/mod/gh.md) - GitHub CLI, más pequeño y más potente que la versión oficial en Go
- [`gt`](/es/mod/gt.md) - Soporte para Gitee
- [`gl`](/es/mod/gl.md), [`cb`](/es/mod/cb.md) - GitLab, Codeberg (terminado, pendiente de pruebas antes de la publicación)
:::
:::li Módulos de IA
- [`openai`](/es/mod/openai.md), [`gemini`](/es/mod/gemini.md) - Acceso a los LLM
- [`txt`](/es/mod/txt.md), [`tran`](/es/mod/tran.md), [`co`](/es/mod/co.md) - Integración en el proceso de la línea de comandos
:::
:::li CLI de API de nube pública
En desarrollo, requiere un testing exhaustivo antes de la publicación
:::
::::


### Mejoras de los comandos habituales

- [`x git`](/es/mod/git.md), [`x githook`](/es/mod/githook.md), [`x gitconfig`](/es/mod/gitconfig.md)
- [`x cd`](/es/mod/cd.md) - [módulo cd](/es/mod/cd.md), similar a `autojump` o `z`, pero escrito en shell/awk

### Otros módulos

- [`x theme`](/es/mod/theme.md) - [módulo theme](/es/mod/theme.md), gestor de temas ligero compatible con bash/dash/ash/zsh
- [`x hub`](/es/mod/hub.md) - [módulo hub](/es/mod/hub.md), plataforma de publicación y despliegue de scripts (próximamente)
- [`x ws`](/es/mod/ws.md) - [módulo ws](/es/mod/ws.md), herramienta de gestión de entornos de proyecto que combina [env](/es/mod/env.md)/[pkg](/es/pkg/.md)


## Mejora, no sustitución: colaboración con los comandos nativos

Los módulos de X-CMD no están pensados para reemplazar por completo a los comandos nativos, sino para mejorarlos y complementarlos. X-CMD se centra en mejorar la experiencia de las funciones más usadas mediante mecanismos de extensión flexibles, ofreciendo una interacción más cómoda y funcionalidades más potentes.

x-cmd no intenta reemplazar por completo a los comandos nativos por estas razones:

- **Cobertura incompleta de funcionalidades:** cada actualización de versión de los comandos nativos puede introducir incompatibilidades. Aunque x-cmd se actualiza con más frecuencia, no encapsula (ni necesita encapsular) todas las funciones de los comandos nativos. x-cmd se centra en mejorar la experiencia de las funciones más usadas (en torno al 20 %), en lugar de perseguir una replicación funcional completa.
- **No puede sustituir por completo la estabilidad de los comandos nativos:** los comandos nativos instalados a nivel de sistema suelen priorizar la estabilidad. x-cmd se centra más en ofrecer una interacción más cómoda y una mejor experiencia de usuario, pero eso no significa que pueda reemplazar por completo las ventajas de estabilidad de los comandos nativos.

Aquí, **tomando como ejemplo el módulo [docker](/es/mod/docker.md):**

- `x docker` puede ejecutar todos los subcomandos de docker, pero el módulo se centra sobre todo en gestionar las funciones habituales como imágenes, contenedores, redes y registros.
- Para esos escenarios habituales, x-cmd ofrece alias más cortos (por ejemplo, `img` apunta a `image`; en entornos interactivos, `x docker` se puede abreviar como `xd`) y mejoras de visualización más ricas.
- En escenarios de script, los comandos `docker` nativos siguen siendo la primera opción en igualdad de condiciones.

**El valor de introducir `x docker`:**

1. **Experiencia interactiva más amigable:** x-cmd ofrece comandos más cortos, alias y mejoras de visualización, lo que simplifica las operaciones habituales.
2. **Aliviar la presión de las actualizaciones de los comandos nativos:** los comandos nativos instalados a nivel de sistema suelen actualizarse con menos frecuencia para garantizar la estabilidad. x-cmd puede actualizarse con más frecuencia y ofrecer mejoras no esenciales de la experiencia de usuario y optimizaciones de script sin afectar a la estabilidad de los comandos nativos.
3. **Descargar y usar bajo demanda mejoras de comandos externos:** x-cmd puede aprovechar las ventajas del shell script para invocar cómodamente comandos externos y ampliar su funcionalidad. Estas mejoras suelen ser difíciles de integrar en los comandos nativos debido a las limitaciones de tamaño de los binarios. x-cmd puede descargar bajo demanda los comandos externos correspondientes para lograr esas mejoras.

En resumen, `x docker` y `docker` son dos herramientas distintas. Aunque al diseñar `x docker` damos mucha importancia a la alineación de conceptos y evitamos la confusión de un mismo concepto con implementaciones diferentes, esperamos que los usuarios no lo vean como un sustituto directo.

Del mismo modo, los principios y el razonamiento anteriores se pueden extender a otros módulos, como `x git` <sup><code>xg</code></sup> frente a `git`, o `x lua` frente a `lua`

## [Apóyanos](/es/start/support-us.md)

- X-CMD es un conjunto grande e interesante de herramientas que sigue la filosofía de Unix.
- Mi objetivo es convertirlo en un conjunto de herramientas seguro, transparente y potente.
- Empezó con Bash, pero fue tomando forma en shell/awk, integrándose con naturalidad en los ecosistemas de scripts modernos, las herramientas binarias de código abierto, los servicios en la nube y la IA/LLM.
- Sobre la base de entornos Unix/POSIX, X-CMD se convertirá en un asistente esencial para los desarrolladores de código abierto, reuniendo la sabiduría colectiva para abrir camino a la imaginación y la creatividad, y abriendo posibilidades infinitas.

Ahora, invitamos a todos a:

- Instalación rápida: `eval "$(curl https://get.x-cmd.com)"`
- Información de instalación más detallada: [start/install](/es/start/.md)
- Apóyanos [más](/es/start/support-us.md) (recomienda a tus amigos, deja una estrella o contrata nuestros servicios Hub)

¡Gracias por tu apoyo!
