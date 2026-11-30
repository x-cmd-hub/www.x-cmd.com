---
url: /es/mod/moonshot/--cur.md
---
# x moonshot --cur

Gestión de los valores predeterminados de la sesión actual


::: info
- apikey: establecer la clave API de moonshot
- model: establecer el modelo de la IA de moonshot
- endpoint: establecer el endpoint, no es necesario
- proxy: configurar el proxy de red para las solicitudes de la API
:::


## Uso

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | Listar todos los valores actuales de la sesión |


### x moonshot --cur clear

Borrar todos los valores predeterminados de la sesión actual y restablecer los valores predeterminados del registro de configuración


- **Uso**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

Listar todos los valores actuales de la sesión


- **Uso**:

```sh
x moonshot --cur ls
```