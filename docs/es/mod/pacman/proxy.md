---
url: /es/mod/pacman/proxy.md
---
# x pacman proxy

Mostrar o cambiar el proxy actual usado por pacman

## Ejemplos

Establecer el proxy usado por pacman

```sh
x pacman proxy use --httpx 127.0.0.1:8234
```

Establecer un proxy temporal que solo sea válido para el Shell actual

```sh
x pacman proxy try --httpx 127.0.0.1:8234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pacman proxy use](#x-pacman-proxy-use) | Establecer el proxy usado por pacman |
| [x pacman proxy unuse](#x-pacman-proxy-unuse) | Quitar el proxy usado por pacman |
| [x pacman proxy try](#x-pacman-proxy-try) | Establecer un proxy que solo sea válido para el Shell actual |
| [x pacman proxy untry](#x-pacman-proxy-untry) | Quitar un proxy que solo sea válido para el Shell actual |
| [x pacman proxy run](#x-pacman-proxy-run) | Ejecutar el código del proxy |


### x pacman proxy use

Establecer el proxy usado por pacman


- **Uso**:

```sh
x pacman proxy|--xproxy use
```

### x pacman proxy unuse

Quitar el proxy usado por pacman


- **Uso**:

```sh
x pacman proxy|--xproxy unuse
```

### x pacman proxy try

Establecer un proxy que solo sea válido para el Shell actual


- **Uso**:

```sh
x pacman proxy|--xproxy try
```

### x pacman proxy untry

Quitar un proxy que solo sea válido para el Shell actual


- **Uso**:

```sh
x pacman proxy|--xproxy untry
```

### x pacman proxy run

Ejecutar el código del proxy


- **Uso**:

```sh
x pacman proxy|--xproxy run
```