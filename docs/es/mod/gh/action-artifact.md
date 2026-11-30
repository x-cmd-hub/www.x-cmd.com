---
url: /es/mod/gh/action-artifact.md
---
# x gh action artifact

Gestión de artefactos

## Ejemplos

Listar los artefactos de un repositorio

```sh
x gh action artifact ls --repo <owner/repo>
```

Descargar el artefacto &lt;artifact_id&gt; de los artefactos del repositorio &lt;owner/repo&gt; en la ruta local predeterminada

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Descargar el artefacto &lt;artifact_id&gt; de los artefactos del repositorio &lt;owner/repo&gt; en la ruta local actual

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interfaz interactiva para mostrar artefactos por propietario |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | Listar los artefactos de un repositorio |
| [x gh action artifact info](#x-gh-action-artifact-info) | Obtener información detallada de los artefactos de una ejecución de flujo de trabajo |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Eliminar un artefacto del repositorio |
| [x gh action artifact download](#x-gh-action-artifact-download) | Descargar un artefacto de los artefactos del repositorio |


### x gh action artifact ls

Interfaz interactiva para mostrar artefactos por propietario


- **Ejemplos**:

Tabla interactiva que muestra información del flujo de trabajo

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

Listar los artefactos de un repositorio


- **Ejemplos**:

Tabla de terminal que muestra información del flujo de trabajo

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Obtener información detallada de los artefactos de una ejecución de flujo de trabajo


- **Ejemplos**:

Obtener los detalles de los artefactos de compilación del flujo de trabajo con ID 1587823767 en el repositorio x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh action artifact info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |


### x gh action artifact rm

Eliminar un artefacto del repositorio


- **Ejemplos**:

Eliminar los artefactos de compilación del flujo de trabajo con ID 1587823767 en el repositorio x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh action artifact rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |


### x gh action artifact download

Descargar un artefacto de los artefactos del repositorio


- **Ejemplos**:

Descargar los artefactos de compilación de la ejecución de flujo de trabajo 1587823767 del repositorio x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Descargar los artefactos de compilación del flujo de trabajo con ID 1587823767 del repositorio `x-cmd/xx` al directorio actual

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Uso**:

```sh
x gh action artifact download|install <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |
