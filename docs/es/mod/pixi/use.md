---
url: /es/mod/pixi/use.md
---
# x pixi use

Gestión de paquetes de software en el entorno del usuario. De forma predeterminada, equivale a ejecutar `x pixi use add <pkg> [pkg...]` o `pixi global install <pkg> [pkg...]`.

## Ejemplos

Instalar jq en el entorno del usuario. Equivalente a `pixi global install jq`

```sh
x pixi use jq
```

Instalar fish shell y jq en el entorno del usuario. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Desinstalar el paquete de software en el entorno del usuario. Esto es lo mismo que ejecutar el comando `pixi global uninstall`

```sh
x pixi use rm jq
```

## Uso

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Instalar el paquete en el entorno del usuario. Equivalente a `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | Lista todos los paquetes de Pixi instalados en el entorno del usuario. Equivalente a `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Desinstalar el paquete de software en el entorno del usuario. Esto es lo mismo que ejecutar el comando `pixi global uninstall` |


### x pixi use add

Instalar el paquete en el entorno del usuario. Equivalente a `pixi global install`.


- **Uso**:

```sh
x pixi use add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |


### x pixi use ls

Lista todos los paquetes de Pixi instalados en el entorno del usuario. Equivalente a `pixi global ls`.


- **Uso**:

```sh
x pixi use ls
```

### x pixi use rm

Desinstalar el paquete de software en el entorno del usuario. Esto es lo mismo que ejecutar el comando `pixi global uninstall`


- **Uso**:

```sh
x pixi use rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |
