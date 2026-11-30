---
url: /es/mod/lms/--cfg.md
---
# x lms --cfg

Gestionar la configuración

## Uso

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | Borrar todos los valores por defecto de la sesión actual y restaurar los valores por defecto del registro de configuración |
| [x lms --cfg cat](#x-lms-cfg-cat) | Listar todos los valores actuales de la sesión |


### x lms --cfg clear

Borrar todos los valores por defecto de la sesión actual y restaurar los valores por defecto del registro de configuración


- **Uso**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x lms --cfg cat
```