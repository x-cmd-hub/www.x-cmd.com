---
url: /es/mod/ask.md
---
# x ask

Envía una solicitud a la IA y obtén una respuesta.



Características:
- Filtra explicaciones y razonamientos sobrantes, y devuelve solo el resultado limpio
- Admite generación de código, procesamiento de texto, preguntas y respuestas y más


::: tip Buenas prácticas:
1. Sé específico en tu solicitud para obtener resultados directos
2. Indica el lenguaje de programación cuando pidas código
3. Devuelve un código de salida distinto de cero en caso de error, compatible con scripts
:::


## Ejemplos

Ejemplo: pedir una explicación a la IA

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

Ejemplo: generar código Python

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

Ejemplo: generar un mensaje de Conventional Commits

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

Ejemplo: traducir texto, generar solo la traducción

```sh
x ask "Translate 'hello world' into French, output translation only"
```

Ejemplo: resumir un texto largo en puntos

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Uso

```sh
x ask
```