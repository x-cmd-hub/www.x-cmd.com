---
url: /es/start/faq.md
---

# Preguntas frecuentes sobre X-CMD

## Q0: Por qué [1min](/es/1min/.md) usa Shell en lugar de lenguajes de nivel superior

Antes de explorar Shell y AWK ya había implementado soluciones similares en TypeScript, Go, Rust y C. Las consideraciones principales fueron:

::::ul
:::li Disponibilidad universal
Shell y AWK existen en la mayoría de los sistemas servidor, y su descarga no necesita ningún runtime adicional
:::

:::li Fuerte capacidad de pegamento
Shell tiene una excelente capacidad de interacción con el sistema, lo que lo hace adecuado para envolver y extender
:::

:::li Arranque rápido
El tiempo de arranque de Shell es extremadamente rápido, lo que minimiza el overhead que introduce el envoltorio
:::
::::

En estos tres años ha habido muchas consideraciones detalladas. Por ejemplo, POSIX Shell y AWK tienen muchas limitaciones y problemas de eficiencia en la ejecución; por el camino se tomaron algunas decisiones y rodeos. Escribiré sobre los detalles de la evolución técnica en un artículo aparte más adelante.

## Q1: Conflictos y sobrescrituras con software similar

> **Pregunta original**: Configuro el tema de ohmyzsh + starship en .zshrc, junto con algunos plugins y muchos ajustes. ¿Tendrá x-cmd prioridad sobre lo mío?

x-cmd está diseñado para evitar en lo posible los conflictos habituales de variables y funciones.

Tomando nvm como ejemplo:
- Después de instalar nvm y luego x-cmd, nvm sigue funcionando
- Si además instalas node con x-cmd env, cuál se usa depende del orden de carga en bashrc/zshrc — **el último sobrescribe al anterior**

De forma similar, si usas a la vez los temas de ohmyzsh y los de x-cmd, el que se carga después sobrescribe al anterior. Desactivar los temas de x-cmd normalmente no afecta a los de ohmyzsh. Si encuentras algún fallo, repórtalo en [GitHub Issues](https://github.com/x-cmd/x-cmd/issues).

## Q2: El impacto de x-cmd en el entorno

::::ul
:::li Filosofía de diseño
Ligero, rápido, transparente y poco invasivo
:::

:::li Método de carga
Solo añade una línea de código de carga a bashrc/zshrc con los comentarios especiales de x-cmd, que puedes comentar manualmente en cualquier momento si no quieres cargarlo
:::

:::li Ubicación del almacenamiento
Todas las cachés, los paquetes y los directorios de instalación están bajo `$HOME/.x-cmd.root`
:::
::::

Imagino x-cmd como un AK47: diseño sencillo, alta fiabilidad, gran potencia de fuego, **capaz de funcionar en entornos hostiles** (funciona con el ash de alpine y el dash de debian, con una experiencia de uso bastante consistente).

**La diferencia es que x-cmd también tiene capacidades de invocación**: pkg introduce software binario y los ecosistemas de otros lenguajes de scripting, y el webclient basado en curl puede llamar con facilidad a servicios de nube o de IA.

## Q3: El impacto de x-cmd en la velocidad de arranque del shell

**x-cmd ha hecho optimizaciones considerables en el arranque**:

::::ul
:::li Tiempo de carga
Tomando un MacBook M1 como ejemplo:
- cargar bash lleva unos 50ms
- cargar zsh lleva unos 120ms (la mitad se va en cargar bash-completion/zsh-completion)
:::

:::li Optimización futura
Estos dos frameworks acabarán siendo sustituidos por completo por el framework advise de x-cmd, con un objetivo de diseño de menos de 50ms
:::

:::li Rendimiento extremo
Cuando x-cmd se introduce como biblioteca de shell, la carga tarda unos 13ms en un MacBook M1. La idea es dedicar otros 10ms a cargar advise, completando la carga dentro de 25ms
:::
::::

Ya hace más que muchos frameworks (asdf/nvm/pyenv + oh-my-zsh), pero con menos tiempo de carga.

## Q4: ¿Se puede personalizar y extender x-cmd

Sí, y ese es el objetivo más importante.

### Para usuarios de Shell

1. Simplemente define una función `___x_cmd_<name>` y ya podrás usarla con `x <name>`
2. Hay muchas áreas que conviene explorar más: completados personalizados rápidos (implica perfeccionar el módulo advise), prompts de IA (estandarización de la interfaz), generación del help
3. Se proporcionarán especificaciones mejores más adelante

### Para usuarios de Python/Node/Perl/Ruby

1. Como equipo de desarrollo profesional de POSIX Shell, no recomendamos desarrollar con POSIX Shell — hay demasiados problemas de compatibilidad que tener en cuenta
2. Casi siempre conviene desarrollar con python/node/perl/ruby; estos lenguajes están estandarizados y cuentan con herramientas universales de gestión de paquetes. Los problemas de despliegue los resuelven x-cmd pkg y mod
3. Una vez escrito el script, en cualquier entorno con x-cmd instalado basta con ejecutar `x <ruta del script>`, y x-cmd resolverá las dependencias automáticamente y lo ejecutará

## Q5: Sincronización y exportación de la configuración

> **Pregunta original**: Para los módulos theme y env, ¿existe alguna función de sincronización/migración/exportación de la configuración? Configuración multiplataforma

El módulo hub y el servicio hub se publicarán pronto para resolver este problema, gestionando la subida y la bajada de los archivos de configuración. El enfoque cauto no se debe a problemas de implementación de la funcionalidad, sino a que hay que considerar con cuidado la privacidad y la protección con cifrado/seguridad de los datos importantes.

Se nota el peso de las expectativas, pero hace falta tiempo para avanzar con cuidado, sin querer introducir problemas de compatibilidad al añadir funciones.

## Q6: [pkg](/es/pkg/.md), [mod](/es/mod/.md) y mejora de funcionalidades

> **Pregunta original**: Las aplicaciones de herramientas se han reforzado, pero ¿los usuarios que quieren algo que funcione out of the box o con menos configuración prefieren devutils o aplicaciones más visuales?

::::ul
:::li Coexistencia
x-cmd no excluye ninguna herramienta existente y busca una coexistencia armónica con las herramientas que ya hay, aunque haya funciones que se solapen
:::

:::li Escenarios generales
Los objetivos de diseño apuntan a escenarios generales: se puede usar tanto en entornos de desarrollo locales como por parte de ingenieros de operaciones en servidores desconocidos — con una invasividad mínima
:::

:::li Diseño de la interfaz
Se buscan componentes sencillos pero eficientes, que ofrezcan soluciones en dominios distintos con los mismos patrones de interacción. Las operaciones, el nombrado y las interacciones de gh, gt y gl se mantienen lo más consistentes posible
:::

:::li Dirigido a usuarios profesionales
El diseño apunta en última instancia a los usuarios profesionales. El usuario principiante es un estado transitorio; quien usa las herramientas a menudo acabará siendo un usuario profesional. Se hicieron muchas aportaciones para que el arranque sea amigable para los principiantes, y muchos comandos funcionan tal cual
:::

:::li La navaja de Occam
No multiplicar las entidades más allá de lo necesario. No introduciremos conceptos transitorios solo para bajar la curva de aprendizaje; esos conceptos sobrantes aumentan la complejidad cuando los usuarios alcanzan el nivel profesional. Que los usuarios empiecen antes con demostraciones, tldr, ejemplos concretos y escenarios
:::
::::

La aparición de la IA me convence de que mantener la precisión profesional y la simplicidad es lo correcto — la IA por sí sola ya puede dar a los usuarios suficiente orientación.

## Q7: [Requisitos de configuración de atajos](/es/mod/.md)

1. Los usuarios pueden lanzar la instalación de fzf de x-cmd con `x fzf`, o instalar fzf por su cuenta y usarlo como recomienda el sitio oficial
2. El objetivo de x-cmd es ofrecer a los usuarios más posibilidades cómodas minimizando el resto de costes de esas posibilidades
