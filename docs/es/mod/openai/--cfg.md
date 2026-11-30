---
url: /es/mod/openai/--cfg.md
---
# x openai --cfg

Gestiona elementos de configuración como la clave API, el proxy predeterminado y más


::: info
- apikey: Establecer la clave API de OpenAI
- model: Establecer el modelo de OpenAI
- maxtoken: Establecer el número máximo de tokens para GPT (opcional)
- proxy: Establecer el proxy de red para las solicitudes API
:::


## Ejemplos

Establecer gpt-5.1 como modelo predeterminado.

```sh
x openai --cfg model="gpt-5.1"
```

Muestra la configuración actual del módulo openai.

```sh
x openai --cfg cat
```

## Uso

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Borra todos los valores predeterminados de la sesión actual y vuelve a los valores del registro de configuración |
| [x openai --cfg cat](#x-openai-cfg-cat) | Muestra todos los valores actuales de la sesión |


### x openai --cfg clear

Borra todos los valores predeterminados de la sesión actual y vuelve a los valores del registro de configuración


- **Uso**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

Muestra todos los valores actuales de la sesión


- **Uso**:

```sh
x openai --cfg cat
```