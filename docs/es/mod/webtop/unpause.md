---
url: /es/mod/webtop/unpause.md
---
# x webtop unpause

Reanudar los procesos dentro del contenedor de webtop

## Ejemplos

Reanudar todos los procesos dentro del contenedor x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Reanudar los procesos dentro del contenedor con ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Reanudar todos los procesos dentro de los contenedores de webtop

```sh
x webtop container unpause --all
```

## Uso

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | contenedor |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | todos los contenedores de webtop |


### x webtop unpause --all

todos los contenedores de webtop


- **Uso**:

```sh
x webtop unpause --all|-a
```