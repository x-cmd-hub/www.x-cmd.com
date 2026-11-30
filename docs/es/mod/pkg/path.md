---
url: /es/mod/pkg/path.md
---
# x pkg path

Habilita el paquete pkg añadiendo su directorio bin al PATH del entorno actual, con efecto solo en la sesión de shell actual

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Registra el paquete pkg especificado en el entorno actual |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Elimina el registro del paquete pkg especificado en el entorno actual |
| [x pkg path add](#x-pkg-path-add) | Registra el paquete pkg especificado en el entorno actual |
| [x pkg path rm](#x-pkg-path-rm) | Elimina el registro del paquete pkg especificado en el entorno actual |


### x pkg path --activate

Registra el paquete pkg especificado en el entorno actual


- **Uso**:

```sh
x pkg path --activate [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


### x pkg path --deactivate

Elimina el registro del paquete pkg especificado en el entorno actual


- **Uso**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--sphere` |  | Identificador de sphere, por defecto X |
| `--sphereroot` |  | Ruta raíz de sphere, por defecto $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | El sistema y la arquitectura de CPU que coincide con el paquete, en el formato &lt;os&gt;/&lt;arch&gt;, como linux/x64. Si no se especifica, se usará el sistema y la arquitectura de CPU del entorno actual. |


### x pkg path add

Registra el paquete pkg especificado en el entorno actual


- **Uso**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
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


### x pkg path rm

Elimina el registro del paquete pkg especificado en el entorno actual


- **Uso**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
