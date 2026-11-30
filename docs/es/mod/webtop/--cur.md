---
url: /es/mod/webtop/--cur.md
---
# x webtop --cur

La configuración de webtop que gestiona la sesión actual

## Ejemplos

Al configurar la sesión actual para habilitar el contenedor webtop, se usa el entorno de sistema Ubuntu por defecto

```sh
x webtop --cur os=ubuntu
```

Listar todos los valores actuales de la sesión

```sh
x webtop --cur ls
```

## Uso

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados de los registros de configuración |
| [x webtop --cur ls](#x-webtop-cur-ls) | Listar todos los valores actuales de la sesión |


### x webtop --cur clear

Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados de los registros de configuración


- **Uso**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x webtop --cur|cur ls
```