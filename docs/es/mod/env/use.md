---
url: /es/mod/env/use.md
---
# x env use

Agregar el paquete especificado al entorno del usuario. Potenciado por `x pkg use`.

## Ejemplos

Configurar el uso de node en el entorno del usuario

```sh
x env use node
```

Configurar el entorno del usuario para usar la versión 1.17.13 de go, la versión pypy3.9-v7.3.9 de python y la versión v18.12.0 de node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Actualizar todos los paquetes usados en el entorno del usuario a la versión predeterminada

```sh
x env use --upgrade --all
```

Actualizar los paquetes jq, yq y fzf usados en el entorno del usuario a la versión predeterminada

```sh
x env use --upgrade jq yq fzf
```

## Uso

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Paquete y su versión, formato: &lt;nombre del paquete&gt;[=&lt;versión&gt;] |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | actualiza la versión del paquete especificado en el entorno global, por defecto a la versión 'default' |


### x env use --upgrade

actualiza la versión del paquete especificado en el entorno global, por defecto a la versión 'default'


- **Ejemplos**:

Actualizar todos los paquetes usados en el entorno del usuario a la versión predeterminada

```sh
x env use --upgrade --all
```

Actualizar los paquetes jq, yq y fzf usados en el entorno del usuario a la versión predeterminada

```sh
x env use --upgrade jq yq fzf
```

- **Uso**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Paquete y su versión, formato: &lt;nombre_del_paquete&gt;[=&lt;versión_a_actualizar&gt;] |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Actualiza las versiones de todos los paquetes del entorno global |


### x env use --upgrade --all

Actualiza las versiones de todos los paquetes del entorno global


- **Uso**:

```sh
x env use --upgrade --all
```