---
url: /es/start/performance.md
---

# Rendimiento

Los objetivos de rendimiento de X-CMD buscan equilibrar la funcionalidad y la eficiencia:

::::ul
:::li Compatibilidad con sistemas embebidos
Garantiza un funcionamiento fluido en sistemas Linux embebidos con recursos limitados (como Raspberry Pi 3/4) y ofrece una buena experiencia de uso. Este es el objetivo principal.
:::

:::li Carga rápida
Objetivos para un arranque rápido:
- El tiempo de carga completo en entornos interactivos no supera los 150ms
- En entornos de script no supera los 30ms
- Idealmente, 45ms y 15ms respectivamente en un MacBook M3
:::
::::

Hoy, las pruebas con sistemas embebidos se realizan principalmente en Raspberry Pi 3/4, con recursos relativamente limitados. Una vez que el producto se estabilice, el rendimiento se optimizará de forma continua. El objetivo de X-CMD es funcionar de forma estable en distintos dispositivos Linux embebidos y ofrecer una buena experiencia de CLI.

## Perspectiva del rendimiento: algunas ventajas arquitectónicas naturales

En las [FAQ de principios de diseño](/es/start/design-faq#pure-shell-and-awk-wont-performance-be-poor-and-wont-it-waste-power.md) dimos una respuesta breve. Aquí desarrollamos esos puntos como perspectivas completas: son razonamiento arquitectónico y no datos de benchmark.

### La E/S de red domina; el trabajo de cadenas de la shell no es el cuello de botella

Buena parte de lo que x-cmd une es trabajo limitado por la E/S, a menudo E/S de red. En esas tareas, la espera de red es el coste dominante (normalmente 200ms–2s); el procesamiento de cadenas de la shell en la misma ruta se queda por debajo de 10ms, despreciable frente a la espera de red.

### La sobrecarga de arranque se esquiva con shell puro

Incluso en los ámbitos donde C y compañía brillan, la shell no es necesariamente más lenta. Cualquier tarea lanzada como proceso de shell paga un coste de fork/exec (normalmente 3–10ms). Pero una tarea trivial escrita en shell puro puede completarse con menos de 1ms de cómputo. Eso no es que la shell supere a C: es que no hay coste de arranque por llamada.

Un ejemplo concreto: el módulo `x date`. Lo implementamos en shell puro, no para reinventar la rueda, sino porque en scripts de registro de larga duración no queremos que cada línea pague 3ms por una llamada externa a `date`. `x date` devuelve precisión de milisegundo en unas 0.1ms de principio a fin, lo que resulta especialmente económico cuando se llama repetidamente en scripts de pipeline de varios pasos.

### Memoria: procesos de vida corta frente a residentes de larga duración

x-cmd carga los módulos mediante `source` solo bajo demanda, así que su huella residente se mantiene baja. Más importante aún: cuando un proceso de shell termina su tarea y sale, las bibliotecas cargadas dinámicamente y la memoria que ocupaban se liberan.

Es un paradigma radicalmente distinto al de las aplicaciones JS / Python / Go / Rust de larga duración: esos procesos suelen estar en marcha durante horas o incluso días, y la memoria crece poco a poco con el tiempo.

Compara [OpenClaw](https://github.com/openclaw/openclaw) con `x claw`: `x claw` resuelve el trabajo componiendo procesos de vida corta, apoyándose en los mismos mecanismos estables que el sistema operativo ha perfeccionado durante medio siglo: aislamiento de procesos, carga bajo demanda y liberación de memoria cuando el proceso termina. El crecimiento y la acumulación de memoria que se dan en procesos de larga duración como OpenClaw, y los problemas en cascada de compresión de memoria y presión de swap que arrastran, quedan esquivados por diseño en la vía de `x claw`.

### Rutas intensivas en CPU: x pkg cubre el resto

Para las cargas de trabajo intensivas en CPU, x-cmd se apoya en nuestro sistema [x pkg](/es/start/pkg-management.md) seleccionado a mano: sin root, bajo demanda y con cada binario revisado por nosotros. Eso le da a x-cmd una frontera clara entre "quedarse en el paradigma de la shell" y "ir a por el rendimiento nativo completo".

### El consumo de energía disminuye en consecuencia

Uniendo lo anterior: arranque más rápido, sin forks de proceso innecesarios, el camino más rápido elegido en cada escenario y una liberación de memoria más completa; en conjunto, el consumo de energía disminuye en consecuencia.

> Lo anterior es razonamiento arquitectónico, no datos de benchmark rigurosos. Las cifras concretas se publicarán por separado cuando las tengamos.

## Problemas de rendimiento de Git-Bash y estrategias de mitigación

La implementación de subshells de Git Bash tiene problemas de eficiencia, que afectan sobre todo al renderizado de temas del [módulo theme](/es/mod/theme.md). Se han hecho adaptaciones para abordar este problema y garantizar la experiencia de uso.

::::ul
:::li Actualizar Git Bash
Usar versiones más recientes de Git Bash (Bash 5 o superior) puede mejorar el rendimiento, porque las nuevas funciones reducen la dependencia de comandos externos.
:::
::::

El [módulo theme](/es/mod/theme.md) ofrece funciones de tema similares a las de oh-my-zsh, pero el renderizado del tema y la visualización de la UI de terminal en Git Bash todavía pueden sufrir un ligero retardo en entornos de hardware con recursos limitados.

Aunque WSL2 ofrece un mejor entorno de ejecución e interoperabilidad de recursos con Windows, seguir ofreciendo soluciones de ejecución directa para sistemas nativos sigue siendo crucial. Seguiremos mejorando para proporcionar una experiencia más fluida a los usuarios de Git Bash.
