---
url: /es/mod/umami/me.md
---
# x umami me

Obtener información del usuario actual, equipos y sitios web

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | Obtener información del usuario, equipos o sitios web |


### x umami me ls

Obtener información del usuario, equipos o sitios web


- **Ejemplos**:

Obtener información del usuario actual

```sh
x umami me ls --me
```

Obtener la lista de equipos del usuario

```sh
x umami me ls --teams
```

Obtener la lista de sitios web del usuario

```sh
x umami me ls --websites
```

Obtener información del usuario en formato JSON

```sh
x umami me ls --me --json
```

Obtener equipos en formato JSON

```sh
x umami me ls --teams --json
```

Obtener sitios web en formato JSON

```sh
x umami me ls --websites --json
```

- **Uso**:

```sh
x umami me ls
```