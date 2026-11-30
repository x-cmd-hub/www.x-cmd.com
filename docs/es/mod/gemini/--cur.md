---
url: /es/mod/gemini/--cur.md
---
# x gemini --cur

Gestión de valores predeterminados de la sesión actual


::: info
- apikey: Configurar la clave de API de la clave de gemini
- model: Configurar el modelo de Gemini AI
- endpoint: Configurar el punto final, no necesario
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


## Uso

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Borrar todos los valores predeterminados de la sesión actual y restaurar los valores predeterminados del registro de configuración |


### x gemini --cur clear

Borrar todos los valores predeterminados de la sesión actual y restaurar los valores predeterminados del registro de configuración


- **Uso**:

```sh
x gemini --cur clear
```