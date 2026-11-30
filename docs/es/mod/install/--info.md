---
url: /es/mod/install/--info.md
---
# x install --info

Imprimir a la vez la receta de instalación y la ficha de proyecto de un software


::: tip Equivale a `x install --printinfo` y luego `x install --report`: arriba la receta de instalación local,
abajo la instantánea de la ficha de proyecto obtenida de x-cmd-install-stat.
:::


## Ejemplos

Mostrar los métodos de instalación y la ficha de proyecto de jq

```sh
x install --info jq
```

## Uso

```sh
x install --info <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software que se consultará |
