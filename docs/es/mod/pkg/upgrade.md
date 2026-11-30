---
url: /es/mod/pkg/upgrade.md
---
# x pkg upgrade

Actualiza la versión del paquete especificado usado en el entorno global, de forma predeterminada a la versión 'default'

## Ejemplos

Actualiza todos los paquetes usados en el entorno global a la versión predeterminada

```sh
x pkg upgrade --all
```

Actualiza a la versión predeterminada los paquetes jq, yq y fzf usados en el entorno global

```sh
x pkg upgrade jq yq fzf
```

## Uso

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Actualiza las versiones de todos los paquetes del entorno global |


### x pkg upgrade --all

Actualiza las versiones de todos los paquetes del entorno global


- **Uso**:

```sh
x pkg upgrade --all
```