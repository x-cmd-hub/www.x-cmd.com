---
url: /es/mod/gh/package.md
---
# x gh package

gestión de GitHub packages

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | Listar paquetes por propietario |
| [x gh package info](#x-gh-package-info) | Mostrar información de los paquetes |
| [x gh package rm](#x-gh-package-rm) | Eliminar paquetes |
| [x gh package tag](#x-gh-package-tag) | Gestión de etiquetas de paquetes |


### x gh package ls

Listar paquetes por propietario


- **Ejemplos**:

Listar los paquetes relacionados con contenedores de la organización de Google en GitHub

```sh
x gh package ls --owner google --package_type container
```

- **Uso**:

```sh
x gh package ls
```

### x gh package info

Mostrar información de los paquetes


- **Ejemplos**:

Ver información sobre el paquete slo-generator

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Uso**:

```sh
x gh package info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del paquete |


### x gh package rm

Eliminar paquetes


- **Ejemplos**:

Eliminar el paquete slo-generator

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Uso**:

```sh
x gh package rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del paquete |


### x gh package tag

Gestión de etiquetas de paquetes


- **Ejemplos**:

Listar todas las etiquetas de slo-generator

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | Listar etiquetas de paquetes por propietario |
| [x gh package tag info](#x-gh-package-tag-info) | Obtener información de las etiquetas de los paquetes del propietario |
| [x gh package tag rm](#x-gh-package-tag-rm) | Eliminar las etiquetas de los paquetes del propietario |


### x gh package tag ls

Listar etiquetas de paquetes por propietario


- **Uso**:

```sh
x gh package tag ls
```

### x gh package tag info

Obtener información de las etiquetas de los paquetes del propietario


- **Ejemplos**:

Obtener la etiqueta del paquete slo-generator, ID de etiqueta 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Uso**:

```sh
x gh package tag info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de versión del paquete (obténgalo con `x gh package tag ls`) |


### x gh package tag rm

Eliminar las etiquetas de los paquetes del propietario


- **Ejemplos**:

Eliminar la etiqueta del paquete slo-generator, ID de etiqueta 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Uso**:

```sh
x gh package tag rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de versión del paquete (obténgalo con `x gh package tag ls`) |
