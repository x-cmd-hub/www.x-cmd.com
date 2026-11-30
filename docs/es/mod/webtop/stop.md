---
url: /es/mod/webtop/stop.md
---
# x webtop stop

Detener el contenedor de webtop

## Ejemplos

Detener el contenedor llamado x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Detener el contenedor con el nombre de sufijo 40000

```sh
x webtop container stop 40000
```

Detener el contenedor con ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Detener todos los contenedores de webtop

```sh
x webtop container stop --all
```

## Uso

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Detener todos los contenedores de webtop |


### x webtop stop --all

Detener todos los contenedores de webtop


- **Uso**:

```sh
x webtop stop --all|-a
```