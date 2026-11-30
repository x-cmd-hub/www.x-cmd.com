---
url: /es/mod/mac/systemsetup.md
---
# x mac systemsetup

Ajustes del Sistema

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | Mostrar el informe de ajustes del sistema, que incluye la zona horaria actual, el disco de arranque, el estado del acceso remoto y más |
| [x mac systemsetup time](#x-mac-systemsetup-time) | Obtener o establecer la hora del sistema |
| [x mac systemsetup date](#x-mac-systemsetup-date) | Obtener o establecer la fecha del sistema |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | Obtener o establecer la zona horaria actual |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | Obtener o establecer el disco de arranque |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | Consultar o establecer propiedades del sistema |


### x mac systemsetup report

Mostrar el informe de ajustes del sistema, que incluye la zona horaria actual, el disco de arranque, el estado del acceso remoto y más


- **Uso**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

Obtener o establecer la hora del sistema


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | Obtener la hora del sistema |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | Establecer la hora del sistema |


### x mac systemsetup time get

Obtener la hora del sistema


- **Uso**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

Establecer la hora del sistema


- **Uso**:

```sh
x mac systemsetup|ss time set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Hora (hh:mm:ss) |


### x mac systemsetup date

Obtener o establecer la fecha del sistema


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | Obtener la fecha del sistema |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | Establecer la fecha del sistema |


### x mac systemsetup date get

Obtener la fecha del sistema


- **Uso**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

Establecer la fecha del sistema


- **Uso**:

```sh
x mac systemsetup|ss date set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Fecha (mm:dd:yy) |


### x mac systemsetup timezone

Obtener o establecer la zona horaria actual


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | Listar las zonas horarias compatibles con el sistema |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | Obtener la zona horaria utilizada por el sistema |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | Establecer la zona horaria utilizada por el sistema |


### x mac systemsetup timezone ls

Listar las zonas horarias compatibles con el sistema


- **Uso**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

Obtener la zona horaria utilizada por el sistema


- **Uso**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

Establecer la zona horaria utilizada por el sistema


- **Uso**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Zona horaria |


### x mac systemsetup startupdisk

Obtener o establecer el disco de arranque


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | Listar todos los discos de arranque disponibles |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | Obtener la ruta del disco de arranque utilizada por el sistema |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | Establecer la ruta del disco de arranque utilizada por el sistema |


### x mac systemsetup startupdisk ls

Listar todos los discos de arranque disponibles


- **Uso**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

Obtener la ruta del disco de arranque utilizada por el sistema


- **Uso**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

Establecer la ruta del disco de arranque utilizada por el sistema


- **Uso**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del disco de arranque |


### x mac systemsetup attr

Consultar o establecer propiedades del sistema


- **Ejemplos**:

Obtener el tiempo de inactividad del ordenador antes de entrar en modo de suspensión

```sh
x mac ss attr sleep
```

Establecer en 2 minutos el tiempo de inactividad antes de que el ordenador entre en modo de suspensión

```sh
x mac ss attr sleep 2
```

- **Uso**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Propiedades del Sistema<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | Valores de atributo |
