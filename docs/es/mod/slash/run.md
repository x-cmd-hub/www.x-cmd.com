---
url: /es/mod/slash/run.md
---
# x slash run

Ejecutar el slash command especificado mediante x agent request

## Ejemplos

Ejemplo: ejecutar review con una descripción

```sh
x slash run review "Check the changes in this PR"
```

Ejemplo: ejecutar directamente con una frase descriptiva

```sh
/review "Check the changes in this PR"
```

Ejemplo: mostrar los metadatos de review

```sh
/review --info
```

Ejemplo: mostrar el contenido completo de review

```sh
/review --cat
```

## Uso

```sh
x slash run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del slash command |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--info` | Mostrar los metadatos del slash command sin ejecutarlo |
| `--cat` | Mostrar el contenido completo del slash command sin ejecutarlo |
| `--debug` | Activar el modo de depuración y mostrar el análisis JSON y los registros de eventos en tiempo real |
| `--quick` | Lo más rápido posible, reduciendo el proceso de razonamiento |
