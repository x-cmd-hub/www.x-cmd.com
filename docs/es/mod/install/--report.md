---
url: /es/mod/install/--report.md
---
# x install --report

Mostrar la instantánea más reciente de la ficha del proyecto (popularidad, actividad reciente, scorecard) de un software


::: tip Obtiene latest.card.yml de x-cmd-install-stat, con caché de 1 día para que la vista previa de fzf no vuelva a descargarlo.
Esto es lo que el panel de selección de fzf muestra a la derecha.
:::


## Ejemplos

Mostrar la ficha de proyecto más reciente de jq

```sh
x install --report jq
```

Volcar el YAML sin procesar de la ficha de jq

```sh
x install --report --yml jq
```

## Uso

```sh
x install --report [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software que se consultará |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Emitir el YAML sin procesar de la ficha en lugar de la ficha renderizada |
