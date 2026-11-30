---
url: /es/mod/hn/cfg.md
---
# x hn cfg

Gestionar elementos de configuración como el tiempo de almacenamiento de datos, la ubicación de los datos y el proxy, etc

## Uso

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Borrar todos los valores por defecto establecidos en la sesión actual y volver a los valores por defecto del registro de configuración |
| [x hn cfg cat](#x-hn-cfg-cat) | Listar todos los valores actuales de la sesión |


### x hn cfg clear

Borrar todos los valores por defecto establecidos en la sesión actual y volver a los valores por defecto del registro de configuración


- **Uso**:

```sh
x hn cfg clear
```

### x hn cfg cat

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x hn cfg cat
```