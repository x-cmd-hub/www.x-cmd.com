---
url: /es/mod/bwh/--cfg.md
---
# x bwh --cfg

Gestione el archivo de configuración.


::: warning
Después de usar el comando x bwh --cfg load para cargar el contenido del archivo correspondiente, no puede usar el comando x bwh --cfg cat para ver el contenido del archivo en el entorno de terminal actual.
:::


## Ejemplos

Establece el valor del elemento de configuración veid en el archivo de configuración a 1234567, y el valor de apikey a private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

Obtiene el valor de veid en el archivo de perfil llamado X y luego lo envía a stdout

```sh
x bwh --cfg get --profile X veid
```

Obtiene el valor del campo correspondiente en el archivo config yml, luego lo asigna a la variable correspondiente y lo envía a stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | Volver a establecer los valores de VEID y API KEY |
| [x bwh --cfg load](#x-bwh-cfg-load) | Carga las variables que especifican el archivo config yml para generar los prefijos correspondientes, y usa la config por defecto cuando está vacía |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | Descarga las variables que especifican el prefijo correspondiente generado por el archivo config yml |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | Vuelve a cargar las variables que especifican el prefijo correspondiente generado por el archivo config yml, y usa la config por defecto cuando están vacías |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | Determina si la variable con el prefijo de variable especificado ha sido cargada |
| [x bwh --cfg current](#x-bwh-cfg-current) | Ver la información del perfil actual |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | Eliminar el archivo de configuración |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | Leer y mostrar los archivos de configuración |
| [x bwh --cfg set](#x-bwh-cfg-set) | Establece los valores correspondientes al veid y al apikey de los elementos de configuración del archivo de configuración |
| [x bwh --cfg get](#x-bwh-cfg-get) | Obtiene la información de configuración del archivo de configuración |
| [x bwh --cfg var](#x-bwh-cfg-var) | Establecer variables para archivos de configuración |


### x bwh --cfg init

Volver a establecer los valores de VEID y API KEY


- **Ejemplos**:

Volver a establecer los valores de VEID y API KEY

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Uso**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

Carga las variables que especifican el archivo config yml para generar los prefijos correspondientes, y usa la config por defecto cuando está vacía


- **Ejemplos**:

Carga el archivo config yml especificado

```sh
x bwh --cfg load <config yml file>
```

- **Uso**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

Descarga las variables que especifican el prefijo correspondiente generado por el archivo config yml


- **Ejemplos**:

 Descarga el archivo config yml especificado

```sh
x bwh --cfg unload <config yml file>
```

- **Uso**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

Vuelve a cargar las variables que especifican el prefijo correspondiente generado por el archivo config yml, y usa la config por defecto cuando están vacías


- **Ejemplos**:

Vuelve a cargar el archivo config yml especificado

```sh
x bwh --cfg reload <config yml file>
```

- **Uso**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

Determina si la variable con el prefijo de variable especificado ha sido cargada


- **Uso**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

Ver la información del perfil actual


- **Uso**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

Eliminar el archivo de configuración


- **Ejemplos**:

Eliminar la información del perfil llamado test

```sh
x bwh --cfg rm --profile test
```

- **Uso**:

```sh
x bwh --cfg rm <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

Leer y mostrar los archivos de configuración


- **Ejemplos**:

Leer y mostrar el contenido del archivo de configuración demo_config.yml

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Uso**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

Establece los valores correspondientes al veid y al apikey de los elementos de configuración del archivo de configuración


- **Ejemplos**:

Establece el valor del elemento de configuración veid en el archivo de configuración a 1234567 y el valor de apikey a private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Uso**:

```sh
x bwh --cfg set <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

Obtiene la información de configuración del archivo de configuración


- **Ejemplos**:

Obtiene el valor del veid cuyo nombre de perfil es test

```sh
x bwh --cfg get --profile test veid
```

- **Uso**:

```sh
x bwh --cfg get <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

Establecer variables para archivos de configuración


- **Ejemplos**:

Establece el valor de la variable de perfil veid al valor de veid e imprime el valor de veid en la salida estándar

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Uso**:

```sh
x bwh --cfg var <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` |  |
