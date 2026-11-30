---
url: /es/mod/env/unuse.md
---
# x env unuse

Quitar el paquete especificado del entorno del usuario. Potenciado por `x pkg unuse`.

## Ejemplos

Cancelar bun y go usados por `use`

```sh
x env unuse bun go
```

## Uso

```sh
x env unuse [OPTIONS] <#n>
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
