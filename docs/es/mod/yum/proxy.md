---
url: /es/mod/yum/proxy.md
---
# x yum proxy

Mostrar o cambiar el proxy actual usado por yum

## Ejemplos

Establecer el proxy usado por yum

```sh
x yum proxy use http://127.0.0.1:8234
```

Establecer un proxy temporal válido solo para el shell actual

```sh
x yum proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x yum proxy use](#x-yum-proxy-use) | Establecer el proxy usado por yum |
| [x yum proxy unuse](#x-yum-proxy-unuse) | Quitar el proxy usado por yum |
| [x yum proxy try](#x-yum-proxy-try) | Establecer un proxy válido solo para el shell actual |
| [x yum proxy untry](#x-yum-proxy-untry) | Quitar un proxy válido solo para el shell actual |
| [x yum proxy run](#x-yum-proxy-run) | Ejecutar el código del proxy |


### x yum proxy use

Establecer el proxy usado por yum


- **Uso**:

```sh
x yum proxy|--xproxy use
```

### x yum proxy unuse

Quitar el proxy usado por yum


- **Uso**:

```sh
x yum proxy|--xproxy unuse
```

### x yum proxy try

Establecer un proxy válido solo para el shell actual


- **Uso**:

```sh
x yum proxy|--xproxy try
```

### x yum proxy untry

Quitar un proxy válido solo para el shell actual


- **Uso**:

```sh
x yum proxy|--xproxy untry
```

### x yum proxy run

Ejecutar el código del proxy


- **Uso**:

```sh
x yum proxy|--xproxy run
```