---
url: /es/start/design-consistency.md
---

# La filosofía de x-cmd: la mayor consistencia posible

La complejidad de las líneas de comandos procede de 40 años de conflictos acumulados en los nombres y en las formas de interacción. Imagina que cada aplicación de un sistema operativo se cerrara de una manera distinta. x-cmd intenta aliviar ese problema y ofrece a los usuarios una curva de migración y exploración suave.

## Conceptos y comportamientos introducidos y muy usados en x-cmd

::::ul
:::li La terminología use/try
En los módulos de x-cmd se reutilizan a propósito los términos `use` y `try`:

- `use`: queda activo de forma global
- `try`: solo tiene efecto en la sesión de shell actual

Ejemplo:
```bash
# Usa jq directamente en todas las sesiones de shell de x-cmd
x env use jq

# Usa jq solo en la sesión actual, sin afectar a las demás sesiones
x env try jq
```
:::
:::li Escenarios de aplicación
Además de los módulos env/pkg, los siguientes módulos también usan estos conceptos:

| Categoría | Módulo |
|-----------|--------|
| Gestión de temas | [`x theme`](/es/mod/theme.md), [`x starship`](/es/mod/starship.md), [`x ohmyposh`](/es/mod/ohmyposh.md) |
| Gestión de paquetes | [`x pixi`](/es/mod/pixi.md) ([`x pixi use <pkg>`](/es/mod/pixi.md)), [`x asdf`](/es/mod/asdf.md) ([`x asdf use <pkg>`](/es/mod/asdf.md)), [`x cosmo`](/es/mod/cosmo.md) ([`x cosmo use <pkg>`](/es/mod/cosmo.md)) |
:::
::::
:::li ¿Por qué no install/setup?
Evitamos a propósito términos como `install`, `setup` o incluso `global`. Son términos muy usados, pero cada comando los interpreta de forma distinta, lo que provoca desviaciones importantes.

x-cmd intenta (no sin esfuerzo) evitar el concepto de "installation" en la documentación técnica y, en su lugar, lo amplía hasta el comportamiento real (descargar, aplicar, cargar rutas de binarios en el PATH) para mostrar con claridad la diferencia: cómo x-cmd evita o reduce con cuidado el impacto del software en el entorno y el sistema frente a los comportamientos tradicionales.
:::
:::li `-h` y `--help`
El comportamiento de los parámetros `-h` y `--help` quedó definido por completo solo en los dos últimos años:

1. Son subcomandos, aunque parezcan parámetros (empiezan por `-`)
2. Devuelven 0, no 1, 64 ni otros códigos
3. Salida resaltada en TTY; texto plano en el resto de casos
4. Los formatos JSON y YAML se ofrecerán bajo demanda en el futuro

Este subcomando devuelve la documentación de ayuda estándar, normalmente con ejemplos de tldr y descripciones de los parámetros. Cada descripción de parámetro suele ocupar una línea; si aparece una segunda línea, es información complementaria, y la segunda línea y las siguientes se muestran en gris.
:::
::::

:::details Destinatarios de la documentación de ayuda {open}
La documentación de ayuda no ofrece explicaciones excesivas para las personas y los principiantes:

1. Para quienes ya están familiarizados, tienen un modelo mental básico y son capaces de transferir el conocimiento existente mientras exploran nuevos usos
2. Para los LLM. El agente LLM de x-cmd recopila esta información para entender con precisión el uso de los comandos, preparar el contenido necesario para los usuarios y, en última instancia, generar comandos correctos
:::

## Comportamiento ante una interrupción por SIGINT

::::ul
:::li Devuelve 130 al interrumpirse
Cuando el usuario pulsa Ctrl+C o un proceso recibe una interrupción por SIGINT, el código de salida de la función es 130 de forma uniforme.
:::
:::li Captura de interrupciones y protección del escenario
Si un programa captura el código de salida 130 (por ejemplo, para operaciones de reversión), x-cmd se asegura de que esos comportamientos de captura estén disponibles. A este respecto, el comportamiento por defecto del modo interactivo de Zsh se ha modificado para ser coherente con el resto de shells POSIX.
:::
::::

## Errores de parámetros

1. Devuelve 64 cuando el formato del parámetro es incorrecto
2. Algunos parámetros son incorrectos según el estado actual y suelen clasificarse como 1 u otros valores de retorno; pero en algunos casos, cuando se asume que el usuario proporcionó parámetros inválidos conociendo el estado actual, se devuelve 64

## Subcomando de configuración de módulos `--cfg`

Un comportamiento unificado reciente: en los módulos configurables, la configuración se abre siempre mediante el subcomando `--cfg`.

Antes también se ofrecían los subcomandos `--init` e `init`, pero el término `init` es demasiado común y puede entrar en conflicto con algunos subcomandos nativos.

`cfg` es un término elegido con cuidado: normalmente es una abreviatura de `config` (abreviado habitualmente como `conf`), más el prefijo `--`, lo que reduce los posibles conflictos.

## Comportamiento en TTY y fuera de TTY

1. En entornos TTY, se intenta abrir aplicaciones gráficas o bien ofrecer salida en color

## Subcomando fz

Nos gusta mucho usar fzf para escribir aplicaciones intensivas en información para los módulos. Sin embargo, x-cmd tiene en cuenta primero los entornos particularmente exigentes (entornos donde fzf no se puede usar).

Por eso, las TUI escritas en awk se mantienen y se siguen desarrollando en los módulos correspondientes, incluso estableciéndolas como aplicaciones por defecto. Quien quiera abrir las aplicaciones escritas con fzf puede usar de forma uniforme el subcomando `fz`:

```bash
x ccal fz  # x ccal
```

## Subcomando ls

Siguiendo el principio de que `ls` es la abreviatura de `list`, en la mayoría de los módulos se ofrece un subcomando como `ls` para consultar información.

Por lo general, los datos que procesa `ls` se presentan en forma de tabla; se abre una aplicación TUI de tabla, lo que permite al usuario verlos y operar sobre ellos con facilidad.

En escenarios fuera de TTY, la salida de `ls` será TSV, una estructura de datos muy cómoda para el procesamiento con awk. Además, suele ofrecerse también el formato `--json` o `--yml`.

## El par setup / tdown

Para la semántica emparejada de "establecer un entorno" y "desmontarlo de nuevo", x-cmd usa de forma uniforme el par `setup` / `tdown`:

- `setup`: prepara el entorno (escribir la configuración, añadir al PATH, inicializar el estado, etc.)
- `tdown`: abreviatura de `teardown` — creemos que la pronunciación y la correspondencia de letras de `tdown` encajan de forma más natural con `teardown` en sí, así que lo hemos convertido en una convención

Por qué no quedarnos con el `install` / `uninstall` o el `setup` / `cleanup` más habituales:

- `install` / `uninstall` arrastran una fuerte carga de "instalación a nivel de sistema", que no encaja con el comportamiento real de x-cmd, "descarga bajo demanda, uso en la sesión actual"
- `tdown` se corresponde directamente con `teardown` y evita la incomodidad que pueden transmitir los prefijos de negación del estilo `un-`
- `tdown` se lee con naturalidad — `t` para "tear", `down` para "down" — y se mantiene lo más cerca posible de la palabra original

Ejemplo:

```bash
x agent setup
x agent tdown
```
