---
url: /es/mod/gh/art.md
---
# x gh art

abreviatura de `x gh action artifact`

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interfaz interactiva para mostrar artefactos por propietario |
| [x gh art ll](#x-gh-art-ll) | Listar los artefactos de un repositorio |
| [x gh art info](#x-gh-art-info) | Obtener información detallada de los artefactos de una ejecución de flujo de trabajo |
| [x gh art rm](#x-gh-art-rm) | Eliminar un artefacto del repositorio |
| [x gh art download](#x-gh-art-download) | Descargar un artefacto de los artefactos del repositorio |


### x gh art ls

Interfaz interactiva para mostrar artefactos por propietario


- **Ejemplos**:

Tabla interactiva que muestra información del flujo de trabajo

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Uso**:

```sh
x gh art ls
```

### x gh art ll

Listar los artefactos de un repositorio


- **Ejemplos**:

Tabla de terminal que muestra información del flujo de trabajo

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Uso**:

```sh
x gh art ll
```

### x gh art info

Obtener información detallada de los artefactos de una ejecución de flujo de trabajo


- **Ejemplos**:

Obtener los detalles de los artefactos de compilación del flujo de trabajo con ID 1587823767 en el repositorio x-cmd/xx

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh art info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |


### x gh art rm

Eliminar un artefacto del repositorio


- **Ejemplos**:

Eliminar los artefactos de compilación del flujo de trabajo con ID 1587823767 en el repositorio x-cmd/xx

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Uso**:

```sh
x gh art rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |


### x gh art download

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
x gh art download|install <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del artefacto (obtener con `x gh action artifact ls`) |
