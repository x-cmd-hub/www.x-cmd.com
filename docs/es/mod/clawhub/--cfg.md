---
url: /es/mod/clawhub/--cfg.md
---
# x clawhub --cfg

Gestionar los elementos de configuración (ver/establecer/eliminar)

## Ejemplos

Muestra la configuración actual del módulo clawhub.

```sh
x clawhub --cfg cat
```

Volver al sitio principal (útil cuando la sincronización del espejo se retrasa)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Uso

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Borra todos los valores predeterminados establecidos en la sesión actual y recupera el valor predeterminado del registro de configuración |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | Listar todos los valores actuales de la sesión |


### x clawhub --cfg clear

Borra todos los valores predeterminados establecidos en la sesión actual y recupera el valor predeterminado del registro de configuración


- **Uso**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x clawhub --cfg cat
```