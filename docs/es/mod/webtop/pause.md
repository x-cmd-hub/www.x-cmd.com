---
url: /es/mod/webtop/pause.md
---
# x webtop pause

Pausar todos los procesos dentro del contenedor de webtop

## Ejemplos

Pausar todos los procesos dentro del contenedor x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Pausar los procesos dentro del contenedor con ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pausar todos los procesos dentro de los contenedores de webtop

```sh
x webtop container pause --all
```

## Uso

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | contenedor |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | todos los contenedores de webtop |


### x webtop pause --all

todos los contenedores de webtop


- **Uso**:

```sh
x webtop pause --all|-a
```