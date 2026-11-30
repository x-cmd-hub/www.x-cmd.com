---
url: /es/mod/env/upgrade.md
---
# x env upgrade

Actualizar los paquetes del entorno del usuario a la versión 'default'. Potenciado por `x pkg upgrade`.

## Ejemplos

Actualizar todos los paquetes usados en el entorno del usuario a la versión predeterminada

```sh
x env upgrade --all
```

Actualizar los paquetes jq, yq y fzf usados en el entorno del usuario a la versión predeterminada

```sh
x env upgrade jq yq fzf
```

## Uso

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Paquete y su versión, formato: &lt;nombre_del_paquete&gt;[=&lt;versión_a_actualizar&gt;] |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x env upgrade --all](#x-env-upgrade-all) | Actualiza las versiones de todos los paquetes del entorno global |


### x env upgrade --all

Actualiza las versiones de todos los paquetes del entorno global


- **Uso**:

```sh
x env upgrade --all
```