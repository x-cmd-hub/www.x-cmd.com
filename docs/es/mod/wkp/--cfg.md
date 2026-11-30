---
url: /es/mod/wkp/--cfg.md
---
# x wkp --cfg

Gestionar elementos de configuración como el proxy y el endpoint de la API


::: info
- proxy: Configurar el proxy de red para las solicitudes de la API
- endpoint: Establecer el endpoint de la API para las solicitudes, no es necesario
:::


## Uso

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Obtener todos los valores actuales de la sesión |


### x wkp --cfg clear

Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración


- **Uso**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Obtener todos los valores actuales de la sesión


- **Uso**:

```sh
x wkp --cfg cat
```