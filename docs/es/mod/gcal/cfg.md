---
url: /es/mod/gcal/cfg.md
---
# x gcal cfg

Gestionar los archivos de configuración y las preferencias, como el código de país y el tipo de calendario

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | Borrar todos los valores por defecto establecidos en la sesión actual y volver a los valores por defecto del registro de configuración |
| [x gcal cfg cat](#x-gcal-cfg-cat) | Listar todos los valores actuales de la sesión |
| [x gcal cfg set](#x-gcal-cfg-set) | Establecer los valores por defecto de la sesión actual, incluido el código de país y el tipo de calendario |


### x gcal cfg clear

Borrar todos los valores por defecto establecidos en la sesión actual y volver a los valores por defecto del registro de configuración


- **Uso**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

Establecer los valores por defecto de la sesión actual, incluido el código de país y el tipo de calendario


- **Uso**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | Código de país por defecto para los calendarios de festivos |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | Tipo de formato de calendario |


### x gcal cfg set cc=

Código de país por defecto para los calendarios de festivos


- **Uso**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

Tipo de formato de calendario


- **Uso**:

```sh
x gcal cfg|--cfg set type=
```