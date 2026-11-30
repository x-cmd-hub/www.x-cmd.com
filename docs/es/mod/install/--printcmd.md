---
url: /es/mod/install/--printcmd.md
---
# x install --printcmd

Imprimir solo los comandos de instalación de un software (sin ejecutar)

## Ejemplos

Imprimir los comandos de instalación de bun

```sh
x install --printcmd bun
```

Emitir los comandos de instalación de bun en formato JSON

```sh
x install --printcmd --json bun
```

## Uso

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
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
