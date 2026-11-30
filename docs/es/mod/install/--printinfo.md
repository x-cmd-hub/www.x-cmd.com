---
url: /es/mod/install/--printinfo.md
---
# x install --printinfo

Imprimir información detallada y todos los métodos de instalación de un software (sin ejecutar)

## Ejemplos

Imprimir información detallada y todos los métodos de instalación de bun

```sh
x install --printinfo bun
```

Emitir la información detallada de bun y todos los métodos en formato JSON

```sh
x install --printinfo --json bun
```

## Uso

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software que se consultará |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida en formato JSON (para agentes de IA) |
| `--yml` | Salida en formato YAML |
