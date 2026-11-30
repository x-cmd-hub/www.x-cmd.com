---
url: /es/mod/apk/proxy.md
---
# x apk proxy

Mostrar o cambiar el proxy actual utilizado por apk

## Ejemplos

Establecer el proxy que usa apk

```sh
x apk proxy use http://127.0.0.1:8234
```

Establecer un proxy temporal que solo sea válido para el Shell actual (prioridad mayor que use)

```sh
x apk proxy try http://127.0.0.1:8234
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x apk proxy use](#x-apk-proxy-use) | Establecer el proxy que usa apk |
| [x apk proxy unuse](#x-apk-proxy-unuse) | Quitar el proxy que usa apk |
| [x apk proxy try](#x-apk-proxy-try) | Establecer un proxy que solo sea válido para el Shell actual |
| [x apk proxy untry](#x-apk-proxy-untry) | Quitar un proxy que solo sea válido para el Shell actual |
| [x apk proxy run](#x-apk-proxy-run) | Ejecutar el código del proxy |


### x apk proxy use

Establecer el proxy que usa apk


- **Uso**:

```sh
x apk proxy use
```

### x apk proxy unuse

Quitar el proxy que usa apk


- **Uso**:

```sh
x apk proxy unuse
```

### x apk proxy try

Establecer un proxy que solo sea válido para el Shell actual


- **Uso**:

```sh
x apk proxy try
```

### x apk proxy untry

Quitar un proxy que solo sea válido para el Shell actual


- **Uso**:

```sh
x apk proxy untry
```

### x apk proxy run

Ejecutar el código del proxy


- **Uso**:

```sh
x apk proxy run
```