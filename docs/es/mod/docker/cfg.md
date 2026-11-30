---
url: /es/mod/docker/cfg.md
---
# x docker cfg

Gestionar los archivos de configuración y las preferencias relacionadas con el módulo Docker

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Borrar todos los valores predeterminados de la sesión y volver a los del archivo de configuración |
| [x docker cfg cat](#x-docker-cfg-cat) | Mostrar todos los valores predeterminados actuales de la sesión |
| [x docker cfg set](#x-docker-cfg-set) | Establecer los valores predeterminados de la sesión actual de Docker que usa el módulo |


### x docker cfg clear

Borrar todos los valores predeterminados de la sesión y volver a los del archivo de configuración


- **Uso**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Mostrar todos los valores predeterminados actuales de la sesión


- **Uso**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Establecer los valores predeterminados de la sesión actual de Docker que usa el módulo


- **Uso**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | Usar el espejo de China durante la reconstrucción de la imagen (activar o desactivar) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Imagen predeterminada para la ejecución basada en snap |


### x docker cfg set refitcnmirror=

Usar el espejo de China durante la reconstrucción de la imagen (activar o desactivar)


- **Uso**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Imagen predeterminada para la ejecución basada en snap


- **Uso**:

```sh
x docker cfg|--cfg set snapdefault=
```