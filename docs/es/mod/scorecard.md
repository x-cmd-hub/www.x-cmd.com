---
url: /es/mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard es un proyecto desarrollado por la Open Source Security Foundation (OpenSSF) que automatiza la evaluación de la seguridad y del cumplimiento de las buenas prácticas en proyectos de código abierto.

El módulo `x scorecard` intenta encapsular el servicio API de scorecard.dev en comandos más sencillos para ayudar a desarrolladores y usuarios a utilizar mejor Scorecard e identificar posibles riesgos de seguridad.


::: tip
Ejecutar `x scorecard help` proporciona ayuda para el comando scorecard
:::


## Ejemplos

Mostrar el OpenSSF Scorecard del proyecto github.com/ossf/scorecard

```sh
x scorecard info github.com/ossf/scorecard
```

Buscar proyectos de código abierto soportados por OpenSSF Scorecard

```sh
x scorecard search
```

Abrir el informe de OpenSSF Scorecard del proyecto github.com/ossf/scorecard

```sh
x scorecard open github.com/ossf/scorecard
```

## Uso

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende el subcomando o las opciones de `scorecard` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x scorecard info](/es/mod/scorecard/info.md) | Mostrar el OpenSSF Scorecard de software de código abierto |
| [x scorecard search](/es/mod/scorecard/search.md) | Buscar proyectos de código abierto soportados por OpenSSF Scorecard |
| [x scorecard open](/es/mod/scorecard/open.md) | Abrir el informe de OpenSSF Scorecard del proyecto especificado |
| [x scorecard update](/es/mod/scorecard/update.md) | Actualizar los datos del índice local de scorecard |
