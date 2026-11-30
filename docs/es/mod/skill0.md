---
url: /es/mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

Skill0 es una clase especial de skill, diseñada como el skill cero.

Agrega metaconocimiento de distintos dominios, incluidas las mejores prácticas y las convenciones de datos/comportamiento (p. ej., rule, score).

Reducimos la densidad de información e instillamos al LLM a usar herramientas para obtener en tiempo real, según el entorno actual, desde documentación de primera mano, la red y la comunidad de skills (p. ej., x rfc, x cve, x wkp, agent-browser), a actuar en base a la comprensión y a formar el conjunto de skills personalizado más adecuado junto con la memoria.


::: tip Las skills generales ofrecen guías operativas, datos, conocimiento y metodología actualizados (contenido rico, aunque no siempre se actualizan continuamente).
Skill0 agrega metaconocimiento de distintos dominios (mejores prácticas + convenciones de datos/comportamiento, p. ej., rule, score), carga menos (por diseño) e instillamos al LLM a usar las herramientas adecuadas (x wkp / x rfc / x cve, navegadores, motores de búsqueda, etc.) para obtener el conocimiento más reciente y las prácticas más adecuadas para el entorno actual.
:::

::: tip El LLM actualiza continuamente sus datos de entrenamiento, su metodología y su cadena de razonamiento, pero las alucinaciones de datos no tienen solución: no puedes esperar una compresión sin pérdidas. Las skills de la comunidad y personales pueden estar desactualizadas o tener problemas de seguridad.
La idea: aprovechar la capacidad de actualización continua del LLM para leer skills externas; una vez comprendidas, verificarlas con datos primarios + lógica formal dado el entorno actual, y formar una colección de skills personalizada junto con la memoria.
:::


## Ejemplos

Listar todos los sub-skills.

```sh
x skill0 ls
```

Salida TSV para el procesamiento posterior.

```sh
x skill0 ls --tsv
```

Resolver ccal a su ruta SKILL.md.

```sh
x skill0 which ccal
```

En forma bucket/slug.

```sh
x skill0 which data/ccal
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x skill0 ls](/es/mod/skill0/ls.md) | Listar el catálogo de skill0. Tabla en TTY, TSV en pipe. |
| [x skill0 which](/es/mod/skill0/which.md) | Resolver un nombre de sub-skill a su ruta absoluta. |
