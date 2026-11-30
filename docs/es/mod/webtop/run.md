---
url: /es/mod/webtop/run.md
---
# x webtop run

Crear y ejecutar un nuevo contenedor a partir de una imagen de webtop

## Ejemplos

Crear un contenedor de sistema de escritorio ubuntu-kde a partir de una imagen de webtop

```sh
x webtop container run ubuntu-kde
```

Crear un contenedor ubuntu-kde y establecer 007 como sufijo del contenedor

```sh
x webtop container run --name 007 ubuntu-kde
```

Crear un contenedor ubuntu-kde y establecer que use el puerto 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Uso

```sh
x webtop run <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen de webtop |
