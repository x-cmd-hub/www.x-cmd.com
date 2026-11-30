---
url: /es/mod/termux/pkg.md
---
# x termux pkg

Una versión mejorada del comando pkg de Termux.

## Ejemplos

Buscar e seleccionar interactivamente los paquetes a instalar, equivalente a ejecutar x termux pkg --fz

```sh
x termux pkg
```

Instalar vim usando termux pkg

```sh
x termux pkg install vim
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | Gestionar y cambiar las fuentes de software; equivalente al comando termux-change-repo |
| [x termux pkg snap](#x-termux-pkg-snap) | Instalar automáticamente en Termux los paquetes que faltan y ejecutar el comando deseado. Útil para usar comandos rápidamente sin instalación manual. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | Eliminar todos los paquetes obsoletos de la caché de apt |
| [x termux pkg clean](#x-termux-pkg-clean) | Eliminar todos los paquetes de la caché de apt |
| [x termux pkg files](#x-termux-pkg-files) | Mostrar todos los archivos instalados por los paquetes |
| [x termux pkg install](#x-termux-pkg-install) | Instalar los paquetes especificados |
| [x termux pkg list-all](#x-termux-pkg-list-all) | Listar todos los paquetes disponibles en los repositorios |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | Listar los paquetes instalados |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | Reinstalar los paquetes instalados especificados en la última versión |
| [x termux pkg search](#x-termux-pkg-search) | Buscar paquetes por consulta, por ejemplo por nombre o parte de la descripción |
| [x termux pkg show](#x-termux-pkg-show) | Mostrar metadatos básicos, como las dependencias |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | Desinstalar los paquetes especificados. Los archivos de configuración se conservarán |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | Actualizar todos los paquetes instalados a la última versión |
| [x termux pkg update](#x-termux-pkg-update) | Actualizar las bases de datos de apt desde los repositorios configurados |
| [x termux pkg help](#x-termux-pkg-help) | Mostrar la información de ayuda del comando pkg |


### x termux pkg mirror

Gestionar y cambiar las fuentes de software; equivalente al comando termux-change-repo


- **Uso**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Instalar automáticamente en Termux los paquetes que faltan y ejecutar el comando deseado. Útil para usar comandos rápidamente sin instalación manual.


- **Uso**:

```sh
x termux pkg snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | comando deseado |


### x termux pkg autoclean

Eliminar todos los paquetes obsoletos de la caché de apt


- **Uso**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

Eliminar todos los paquetes de la caché de apt


- **Uso**:

```sh
x termux pkg clean
```

### x termux pkg files

Mostrar todos los archivos instalados por los paquetes


- **Uso**:

```sh
x termux pkg files <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | paquetes |


### x termux pkg install

Instalar los paquetes especificados


- **Uso**:

```sh
x termux pkg install|i <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | paquetes |


### x termux pkg list-all

Listar todos los paquetes disponibles en los repositorios


- **Uso**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

Listar los paquetes instalados


- **Uso**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

Reinstalar los paquetes instalados especificados en la última versión


- **Uso**:

```sh
x termux pkg reinstall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | paquetes |


### x termux pkg search

Buscar paquetes por consulta, por ejemplo por nombre o parte de la descripción


- **Uso**:

```sh
x termux pkg search <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | consulta |


### x termux pkg show

Mostrar metadatos básicos, como las dependencias


- **Uso**:

```sh
x termux pkg show <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | paquetes |


### x termux pkg uninstall

Desinstalar los paquetes especificados. Los archivos de configuración se conservarán


- **Uso**:

```sh
x termux pkg uninstall <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | paquetes |


### x termux pkg upgrade

Actualizar todos los paquetes instalados a la última versión


- **Uso**:

```sh
x termux pkg upgrade
```

### x termux pkg update

Actualizar las bases de datos de apt desde los repositorios configurados


- **Uso**:

```sh
x termux pkg update
```

### x termux pkg help

Mostrar la información de ayuda del comando pkg


- **Uso**:

```sh
x termux pkg help
```