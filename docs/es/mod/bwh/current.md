---
url: /es/mod/bwh/current.md
---
# x bwh current

Ver o modificar la configuración actual del VPS.

## Ejemplos

Establece el VEID para el entorno actual.  Esto determina a qué VPS afectan los comandos posteriores.

```sh
x bwh current set veid=<new_veid>
```

Imprime en la consola la configuración actual del VPS (ruta de configuración, nombre de perfil, VEID, clave API y ajustes de proxy).

```sh
x bwh current print
```

Obtiene la ruta del archivo de configuración actual del VPS y la asigna a la variable `x_`.

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

Obtiene el VEID de la VPS actualmente seleccionada.

```sh
x bwh current getor veid
```

Establece la clave API para la VPS actual.

```sh
x bwh current import apikey:=<API KEY>
```

Borra las variables de configuración de la VPS actual.

```sh
x bwh current clear
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | Establece el valor del campo actual de VPS, guárdalo en el entorno actual como variable y establece varios campos a la vez |
| [x bwh current ls](#x-bwh-current-ls) | Muestra los valores de todos los campos del VPS actual |
| [x bwh current lsi](#x-bwh-current-lsi) | Muestra todos los campos del VPS actual y las variables de entorno correspondientes |
| [x bwh current get](#x-bwh-current-get) | Obtiene el valor del campo correspondiente del VPS actual y lo muestra en stdout |
| [x bwh current get_](#x-bwh-current-get) | Obtiene el valor del campo profile correspondiente al VPS actual y asigna el valor a la variable especificada `x_` |
| [x bwh current getor](#x-bwh-current-getor) | Obtiene el valor del campo correspondiente del VPS actual, toma el valor predeterminado si no existe y lo muestra en stdout |
| [x bwh current print](#x-bwh-current-print) | Muestra la información de los parámetros especificados del VPS actual |
| [x bwh current import](#x-bwh-current-import) | Obtiene el valor del campo correspondiente del VPS actual y asígnalo a la variable correspondiente; puedes asignar varias variables a la vez |
| [x bwh current clear](#x-bwh-current-clear) | Borra el archivo config yml especificado; si se omite, se usa la configuración predeterminada |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

Establece el valor del campo actual de VPS, guárdalo en el entorno actual como variable y establece varios campos a la vez


- **Uso**:

```sh
x bwh current set
```

### x bwh current ls

Muestra los valores de todos los campos del VPS actual


- **Uso**:

```sh
x bwh current ls
```

### x bwh current lsi

Muestra todos los campos del VPS actual y las variables de entorno correspondientes


- **Uso**:

```sh
x bwh current lsi
```

### x bwh current get

Obtiene el valor del campo correspondiente del VPS actual y lo muestra en stdout


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | Muestra el VEID del VPS actual |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | Muestra la API Key del VPS actual |
| [x bwh current get config](#x-bwh-current-get-config) | Muestra la ruta del archivo de configuración del VPS actual |
| [x bwh current get profile](#x-bwh-current-get-profile) | Muestra el valor del campo profile name del entorno del VPS actual |


### x bwh current get veid

Muestra el VEID del VPS actual


- **Uso**:

```sh
x bwh current get veid
```

### x bwh current get apikey

Muestra la API Key del VPS actual


- **Uso**:

```sh
x bwh current get apikey
```

### x bwh current get config

Muestra la ruta del archivo de configuración del VPS actual


- **Uso**:

```sh
x bwh current get config
```

### x bwh current get profile

Muestra el valor del campo profile name del entorno del VPS actual


- **Uso**:

```sh
x bwh current get profile
```

### x bwh current get_

Obtiene el valor del campo profile correspondiente al VPS actual y asigna el valor a la variable especificada `x_`


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | Muestra la ruta del archivo de configuración del VPS actual |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | Muestra el valor del campo profile name del entorno del VPS actual |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | Muestra el VEID del VPS actual |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | Muestra la API Key del VPS actual |


### x bwh current get_ config

Muestra la ruta del archivo de configuración del VPS actual


- **Uso**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

Muestra el valor del campo profile name del entorno del VPS actual


- **Uso**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

Muestra el VEID del VPS actual


- **Uso**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

Muestra la API Key del VPS actual


- **Uso**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

Obtiene el valor del campo correspondiente del VPS actual, toma el valor predeterminado si no existe y lo muestra en stdout


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | Obtiene el valor del campo VEID del VPS actual y lo muestra en stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | Obtiene el valor del campo API Key del VPS actual y lo muestra en stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | Obtiene la ruta del archivo de configuración del VPS actual y la muestra en stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | Obtiene el valor del campo name del archivo de configuración del entorno del VPS actual y lo muestra en stdout |


### x bwh current getor veid

Obtiene el valor del campo VEID del VPS actual y lo muestra en stdout


- **Uso**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

Obtiene el valor del campo API Key del VPS actual y lo muestra en stdout


- **Uso**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

Obtiene la ruta del archivo de configuración del VPS actual y la muestra en stdout


- **Uso**:

```sh
x bwh current getor config
```

### x bwh current getor profile

Obtiene el valor del campo name del archivo de configuración del entorno del VPS actual y lo muestra en stdout


- **Uso**:

```sh
x bwh current getor profile
```

### x bwh current print

Muestra la información de los parámetros especificados del VPS actual


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | El archivo de información de configuración actual del VPS |
| [x bwh current print profile](#x-bwh-current-print-profile) | El perfil del entorno actual del VPS |
| [x bwh current print veid](#x-bwh-current-print-veid) | Muestra el VEID del VPS actual |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | Muestra la API Key del VPS actual |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | Muestra la información del proxy del VPS actual |


### x bwh current print config

El archivo de información de configuración actual del VPS


- **Uso**:

```sh
x bwh current print config
```

### x bwh current print profile

El perfil del entorno actual del VPS


- **Uso**:

```sh
x bwh current print profile
```

### x bwh current print veid

Muestra el VEID del VPS actual


- **Uso**:

```sh
x bwh current print veid
```

### x bwh current print apikey

Muestra la API Key del VPS actual


- **Uso**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

Muestra la información del proxy del VPS actual


- **Uso**:

```sh
x bwh current print proxy
```

### x bwh current import

Obtiene el valor del campo correspondiente del VPS actual y asígnalo a la variable correspondiente; puedes asignar varias variables a la vez


- **Uso**:

```sh
x bwh current import
```

### x bwh current clear

Borra el archivo config yml especificado; si se omite, se usa la configuración predeterminada


- **Uso**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Uso**:

```sh
x bwh current let
```