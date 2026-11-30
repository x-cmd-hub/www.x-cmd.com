---
url: /es/mod/claude/usage.md
---
# x claude usage

Analiza el uso de tokens y los costes

## Ejemplos

Muestra el uso de tokens y los costes de los últimos 7 días

```sh
x claude usage
```

Mostrar el uso de tokens y los costes desde 2025-12-25 hasta ahora

```sh
x claude usage daily --start 2025-12-25
```

Mostrar el uso de tokens y los costes agrupados por proyecto

```sh
x claude usage projects
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Uso diario de tokens y costes |
| [x claude usage monthly](#x-claude-usage-monthly) | Uso mensual de tokens y costes |
| [x claude usage projects](#x-claude-usage-projects) | Uso de tokens y costes por proyecto |


### x claude usage daily

Uso diario de tokens y costes


- **Uso**:

```sh
x claude usage daily [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--start` |  | Fecha de inicio |
| `--end` |  | Fecha de finalización |


### x claude usage monthly

Uso mensual de tokens y costes


- **Uso**:

```sh
x claude usage monthly [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--start` |  | Mes de inicio |
| `--end` |  | Mes final |


### x claude usage projects

Uso de tokens y costes por proyecto


- **Uso**:

```sh
x claude usage projects
```