---
url: /es/mod/pkg/boot.md
---
# x pkg boot

Configura las variables de entorno necesarias para el paquete, como JAVA_HOME para java

## Ejemplos

Configura las variables de entorno necesarias para node

```sh
x pkg boot node
```

## Uso

```sh
x pkg boot [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |
| `#2` | versión del paquete; si no se especifica, se usa la versión predeterminada |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |
