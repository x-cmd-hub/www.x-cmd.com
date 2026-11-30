---
url: /es/mod/osv/vuln.md
---
# x osv vuln

Obtener información de una vulnerabilidad a partir de su ID

## Ejemplos

Obtener la información de vulnerabilidad de OSV-2020-111.

```sh
x osv vuln OSV-2020-111
```

Obtener la información de vulnerabilidad de OSV-2020-111 y mostrarla en formato JSON.

```sh
x osv vuln --json OSV-2020-111
```

## Uso

```sh
x osv vuln [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de vulnerabilidad |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Generar salida en formato YAML |
| `--json` | Generar salida en formato JSON |
