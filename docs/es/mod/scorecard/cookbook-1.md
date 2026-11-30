---
url: /es/mod/scorecard/cookbook-1.md
---

# x scorecard - Evaluación de seguridad con OpenSSF Scorecard

OpenSSF Scorecard es un proyecto desarrollado por la Open Source Security Foundation (OpenSSF) que automatiza la evaluación de la seguridad y el cumplimiento de las buenas prácticas de los proyectos de código abierto. El módulo `x scorecard` envuelve el servicio API scorecard.dev en comandos más sencillos, lo que facilita a desarrolladores y usuarios el uso de Scorecard para identificar posibles riesgos de seguridad.

## Obtener ayuda

Ejecuta el comando `x scorecard help` para obtener la información de ayuda de todos los subcomandos y opciones disponibles.

## Ver la puntuación de seguridad de un proyecto (info/i)

Usa el subcomando `info` o `i` para ver la puntuación de OpenSSF Scorecard de un proyecto de código abierto concreto. Puedes indicar la dirección del proyecto, por ejemplo la de un repositorio de GitHub.

```bash
x scorecard info github.com/ossf/scorecard
```

Este comando muestra los resultados de la puntuación del proyecto. También puedes usar los parámetros `--json`, `--yaml` y `--csv` para indicar el formato de salida:

```bash
x scorecard info --json github.com/ossf/scorecard  # Salida en formato JSON
x scorecard info --yaml github.com/ossf/scorecard  # Salida en formato YAML
x scorecard info --csv github.com/ossf/scorecard   # Salida en formato CSV
```

## Buscar proyectos compatibles (search/s)

Usa el subcomando `search` o `s` para buscar proyectos de código abierto compatibles con OpenSSF Scorecard. Puedes indicar palabras clave para la búsqueda:

```bash
x scorecard search kubernetes
```

## Abrir el informe de un proyecto (open)

Usa el subcomando `open` para abrir el informe de OpenSSF Scorecard de un proyecto concreto:

```bash
x scorecard open github.com/ossf/scorecard
```

Esto abre la página del informe Scorecard del proyecto (si tu sistema tiene configurado un navegador por defecto).

## Actualizar el índice local (update)

El subcomando `update` actualiza los datos del índice local de Scorecard, para que tengas la información más reciente de los proyectos:

```bash
x scorecard update
```

## Ejemplos

::::ul
:::li Mostrar el OpenSSF Scorecard de un proyecto
`x scorecard info github.com/ossf/scorecard`
:::

:::li Buscar proyectos que contengan la palabra "kubernetes"
`x scorecard search kubernetes`
:::

:::li Abrir el informe de OpenSSF Scorecard de un proyecto
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
OpenSSF Scorecard puede ayudarte a evaluar la seguridad de los proyectos de código abierto
:::

## Más información

Visita [https://x-cmd.com](https://x-cmd.com) para más información.
