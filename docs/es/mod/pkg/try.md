---
url: /es/mod/pkg/try.md
---
# x pkg try

Establece el paquete especificado para probarlo en el contexto de la sesión de shell actual

## Ejemplos

Usar la versión predeterminada de jq en la sesión actual del shell

```sh
x pkg try jq
```

Usar la versión predeterminada de bun y la versión 1.17.13 de go en la sesión actual del shell

```sh
x pkg try bun go=1.17.13
```

## Uso

```sh
x pkg try [OPTIONS] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Aplicación pkg y su versión, formato: &lt;nombre del paquete&gt;=&lt;número de versión&gt; |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |
