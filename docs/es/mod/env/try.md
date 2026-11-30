---
url: /es/mod/env/try.md
---
# x env try

Usar el paquete especificado temporalmente en la sesión de shell actual. Potenciado por `x pkg try`.

## Ejemplos

Usar la versión predeterminada de jq en la sesión de shell actual

```sh
x env try jq
```

Usar la versión predeterminada de bun y la versión 1.17.13 de go en la sesión de shell actual

```sh
x env try bun go=1.17.13
```

## Uso

```sh
x env try [OPTIONS] <#n>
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
