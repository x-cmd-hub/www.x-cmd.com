---
url: /es/mod/buse/cur.md
---
# x buse cur

Gestionar los valores predeterminados de la sesión actual de buse

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x buse cur set](#x-buse-cur-set) | Establecer los valores predeterminados de la sesión actual de buse que usa el módulo |


### x buse cur set

Establecer los valores predeterminados de la sesión actual de buse que usa el módulo


- **Uso**:

```sh
x buse cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x buse cur set model=](#x-buse-cur-set-model) | Modelo que se usará |
| [x buse cur set headless=](#x-buse-cur-set-headless) | Activar o desactivar el modo sin interfaz del navegador |
| [x buse cur set mcp=](#x-buse-cur-set-mcp) | Activar o desactivar el modo de servidor MCP |


### x buse cur set model=

Modelo que se usará


- **Uso**:

```sh
x buse cur|--cur set model=
```

### x buse cur set headless=

Activar o desactivar el modo sin interfaz del navegador


- **Uso**:

```sh
x buse cur|--cur set headless=
```

### x buse cur set mcp=

Activar o desactivar el modo de servidor MCP


- **Uso**:

```sh
x buse cur|--cur set mcp=
```