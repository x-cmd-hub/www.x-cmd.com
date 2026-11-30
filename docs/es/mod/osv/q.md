---
url: /es/mod/osv/q.md
---
# x osv q

Consultar las vulnerabilidades de un paquete y una versión dados

## Ejemplos

Consultar las vulnerabilidades de la versión especificada del software

```sh
x osv q -p jq -v 1.7.1
```

Consultar las vulnerabilidades del software especificado

```sh
x osv q -p OSS-Fuzz,jq
```

Consultar las vulnerabilidades relacionadas con el commit especificado

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Uso

```sh
x osv q|query [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | Especificar un paquete |
| `-c`, `--commit` |  | Especificar un commit |
| `-v`, `-version` |  | Especificar una versión |
