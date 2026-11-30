---
url: /es/mod/dnf/proxy.md
---
# x dnf proxy

Mostrar o cambiar el proxy actual usado por dnf

## Ejemplos

Establecer el proxy usado por dnf

```sh
x dnf proxy use http://127.0.0.1:8234
```

Establecer un proxy temporal que solo sea válido para el shell actual (tiene prioridad sobre use)

```sh
x dnf proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dnf proxy use](#x-dnf-proxy-use) | Establecer el proxy usado por dnf |
| [x dnf proxy unuse](#x-dnf-proxy-unuse) | Quitar el proxy usado por dnf |
| [x dnf proxy try](#x-dnf-proxy-try) | Establecer un proxy que solo sea válido para el shell actual |
| [x dnf proxy untry](#x-dnf-proxy-untry) | Quitar un proxy que solo sea válido para el shell actual |
| [x dnf proxy run](#x-dnf-proxy-run) | Ejecutar el código del proxy |


### x dnf proxy use

Establecer el proxy usado por dnf


- **Uso**:

```sh
x dnf proxy use
```

### x dnf proxy unuse

Quitar el proxy usado por dnf


- **Uso**:

```sh
x dnf proxy unuse
```

### x dnf proxy try

Establecer un proxy que solo sea válido para el shell actual


- **Uso**:

```sh
x dnf proxy try
```

### x dnf proxy untry

Quitar un proxy que solo sea válido para el shell actual


- **Uso**:

```sh
x dnf proxy untry
```

### x dnf proxy run

Ejecutar el código del proxy


- **Uso**:

```sh
x dnf proxy run
```