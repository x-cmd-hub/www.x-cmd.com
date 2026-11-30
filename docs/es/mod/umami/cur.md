---
url: /es/mod/umami/cur.md
---
# x umami cur

Configuración del módulo Umami para gestionar la sesión actual

## Uso

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | Borrar todos los valores por defecto de la sesión actual y restablecer los valores por defecto del registro de configuración |
| [x umami cur ls](#x-umami-cur-ls) | Listar todos los valores actuales de la sesión |


### x umami cur clear

Borrar todos los valores por defecto de la sesión actual y restablecer los valores por defecto del registro de configuración


- **Ejemplos**:

Borrar todos los ajustes de la sesión actual

```sh
x umami cur clear
```

- **Uso**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

Listar todos los valores actuales de la sesión


- **Ejemplos**:

Mostrar la configuración de la sesión actual

```sh
x umami cur ls
```

- **Uso**:

```sh
x umami cur|--cur ls
```