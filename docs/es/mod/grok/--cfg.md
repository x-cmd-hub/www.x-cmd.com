---
url: /es/mod/grok/--cfg.md
---
# x grok --cfg

Gestionar elementos de configuración como apikey y modelo

## Uso

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | Borrar todos los valores por defecto establecidos en la sesión actual y restaurar los valores por defecto del registro de configuración |
| [x grok --cfg cat](#x-grok-cfg-cat) | Listar todos los valores actuales de la sesión |


### x grok --cfg clear

Borrar todos los valores por defecto establecidos en la sesión actual y restaurar los valores por defecto del registro de configuración


- **Uso**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x grok --cfg cat
```