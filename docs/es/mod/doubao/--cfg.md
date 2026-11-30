---
url: /es/mod/doubao/--cfg.md
---
# x doubao --cfg

Gestionar elementos de configuración como apikey y model

## Ejemplos

Establecer el modelo predeterminado en doubao-seed-evolving.

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Mostrar la configuración actual del módulo doubao.

```sh
x doubao --cfg cat
```

## Uso

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Borrar todos los valores predeterminados de la sesión actual y restaurar los valores predeterminados de los registros de configuración |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | Listar todos los valores actuales de la sesión |


### x doubao --cfg clear

Borrar todos los valores predeterminados de la sesión actual y restaurar los valores predeterminados de los registros de configuración


- **Uso**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x doubao --cfg cat
```