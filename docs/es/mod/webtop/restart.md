---
url: /es/mod/webtop/restart.md
---
# x webtop restart

Reiniciar el contenedor de Webtop.

## Ejemplos

Reiniciar el contenedor llamado x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Reiniciar el contenedor con el nombre de sufijo 40000

```sh
x webtop container restart 40000
```

Reiniciar el contenedor con ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

## Uso

```sh
x webtop restart <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenedor |
