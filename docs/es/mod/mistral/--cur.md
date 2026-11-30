---
url: /es/mod/mistral/--cur.md
---
# x mistral --cur

Gestión de los valores por defecto de la sesión actual


::: info
- apikey: Configurar la clave de API de mistral
- model: Configurar el modelo de mistral ai
- endpoint: Configurar el endpoint, no es necesario
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


## Uso

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Borrar todos los valores por defecto establecidos en la sesión actual y restablecer los valores por defecto del registro de configuración |
| [x mistral --cur ls](#x-mistral-cur-ls) | Listar todos los valores actuales de la sesión |


### x mistral --cur clear

Borrar todos los valores por defecto establecidos en la sesión actual y restablecer los valores por defecto del registro de configuración


- **Uso**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x mistral --cur ls
```