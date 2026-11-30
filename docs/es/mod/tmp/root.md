---
url: /es/mod/tmp/root.md
---
# x tmp root

Gestión del directorio raíz temporal (predeterminado: get)

## Uso

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Subcomando (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Ruta (solo necesaria para el subcomando set) |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Obtener el directorio raíz temporal actual |
| [x tmp root set](#x-tmp-root-set) | Definir el directorio raíz temporal |


### x tmp root get

Obtener el directorio raíz temporal actual


- **Uso**:

```sh
x tmp root get
```

### x tmp root set

Definir el directorio raíz temporal


- **Uso**:

```sh
x tmp root set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del nuevo directorio raíz temporal |
