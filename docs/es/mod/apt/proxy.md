---
url: /es/mod/apt/proxy.md
---
# x apt proxy

Mostrar o cambiar el proxy actual usado por apt

## Ejemplos

Establecer el proxy usado por apt

```sh
x apt proxy use http://127.0.0.1:8234
```

Establecer un proxy temporal válido solo para el Shell actual

```sh
x apt proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apt proxy use](#x-apt-proxy-use) | Establecer el proxy usado por apt |
| [x apt proxy unuse](#x-apt-proxy-unuse) | Eliminar el proxy usado por apt |
| [x apt proxy try](#x-apt-proxy-try) | Establecer un proxy válido solo para el Shell actual |
| [x apt proxy untry](#x-apt-proxy-untry) | Eliminar un proxy válido solo para el Shell actual |
| [x apt proxy run](#x-apt-proxy-run) | Ejecutar el código del proxy |


### x apt proxy use

Establecer el proxy usado por apt


- **Uso**:

```sh
x apt proxy use
```

### x apt proxy unuse

Eliminar el proxy usado por apt


- **Uso**:

```sh
x apt proxy unuse
```

### x apt proxy try

Establecer un proxy válido solo para el Shell actual


- **Uso**:

```sh
x apt proxy try
```

### x apt proxy untry

Eliminar un proxy válido solo para el Shell actual


- **Uso**:

```sh
x apt proxy untry
```

### x apt proxy run

Ejecutar el código del proxy


- **Uso**:

```sh
x apt proxy run
```