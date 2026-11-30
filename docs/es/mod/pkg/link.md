---
url: /es/mod/pkg/link.md
---
# x pkg link

Habilita el paquete pkg globalmente enlazando simbólicamente sus ejecutables shim en el directorio bin compartido de pkg, que ya está en el PATH global

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Registra el paquete pkg especificado en el entorno global |
| [x pkg link rm](#x-pkg-link-rm) | Elimina el registro del paquete pkg especificado en el entorno global |
| [x pkg link exist](#x-pkg-link-exist) | Comprueba si el paquete pkg especificado está registrado en el entorno global |
| [x pkg link ls](#x-pkg-link-ls) | Lista los paquetes pkg registrados en el entorno global |


### x pkg link add

Registra el paquete pkg especificado en el entorno global


- **Uso**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |
| `#2` | versión del paquete; si no se especifica, se usa la versión predeterminada |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sociality` |  | Establece el sociality del paquete pkg especificado, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


### x pkg link rm

Elimina el registro del paquete pkg especificado en el entorno global


- **Uso**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |
| `#2` | versión del paquete; si no se especifica, se usa la versión predeterminada |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


### x pkg link exist

Comprueba si el paquete pkg especificado está registrado en el entorno global


- **Uso**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |
| `#2` | versión del paquete; si no se especifica, se usa la versión predeterminada |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


### x pkg link ls

Lista los paquetes pkg registrados en el entorno global


- **Uso**:

```sh
x pkg link ls [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |
