---
url: /es/mod/deepseek/--cfg.md
---
# x deepseek --cfg

Gestionar elementos de configuración como apikey y model

## Ejemplos

Establecer deepseek-reasoner como modelo predeterminado.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Mostrar la configuración actual del módulo deepseek.

```sh
x deepseek --cfg cat
```

## Uso

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Borrar todos los valores predeterminados establecidos en la sesión actual y restablecer los valores predeterminados del registro de configuración |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | Listar todos los valores actuales de la sesión |


### x deepseek --cfg clear

Borrar todos los valores predeterminados establecidos en la sesión actual y restablecer los valores predeterminados del registro de configuración


- **Uso**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x deepseek --cfg cat
```