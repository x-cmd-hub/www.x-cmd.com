---
url: /es/mod/kimi/--cur.md
---
# x kimi --cur

Gestión de los valores predeterminados de la sesión actual


::: info
- apikey: Configurar la clave de API de kimi code key
- model: Configurar el modelo de la IA de kimi code
- endpoint: Configurar el endpoint, no es necesario
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


## Uso

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración |
| [x kimi --cur ls](#x-kimi-cur-ls) | Listar todos los valores actuales de la sesión |


### x kimi --cur clear

Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración


- **Uso**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x kimi --cur ls
```