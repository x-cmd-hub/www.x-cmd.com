---
url: /es/mod/buse/cfg.md
---
# x buse cfg

Gestionar los archivos de configuración y las preferencias del módulo buse

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Borrar todos los valores predeterminados de la sesión y volver a los valores predeterminados del archivo de configuración |
| [x buse cfg cat](#x-buse-cfg-cat) | Mostrar todos los valores predeterminados actuales de la sesión |
| [x buse cfg set](#x-buse-cfg-set) | Establecer los valores predeterminados de la sesión actual de buse que usa el módulo |


### x buse cfg clear

Borrar todos los valores predeterminados de la sesión y volver a los valores predeterminados del archivo de configuración


- **Uso**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Mostrar todos los valores predeterminados actuales de la sesión


- **Uso**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Establecer los valores predeterminados de la sesión actual de buse que usa el módulo


- **Uso**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Modelo que se usará |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Activar o desactivar el modo sin interfaz del navegador |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | Activar o desactivar el modo de servidor MCP |


### x buse cfg set model=

Modelo que se usará


- **Uso**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Activar o desactivar el modo sin interfaz del navegador


- **Uso**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

Activar o desactivar el modo de servidor MCP


- **Uso**:

```sh
x buse cfg|--cfg set mcp=
```