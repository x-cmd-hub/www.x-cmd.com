---
url: /es/mod/gemini/--cfg.md
---
# x gemini --cfg

Gestionar elementos de configuración como apikey, etc.


::: info
- apikey: Configurar la clave de API de la clave de gemini
- model: Configurar el modelo de Gemini AI
- temperature: Configurar la aleatoriedad de la generación de texto de Gemini AI
- proxy: Configurar el proxy de red para las solicitudes de la API
:::


## Ejemplos

Establecer el modelo predeterminado en gemini-3-pro-preview.

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

Imprimir la configuración actual del módulo gemini.

```sh
x gemini --cfg cat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | Mostrar el elemento de configuración |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | elegir modelo |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | configurar proxy |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | Punto final de la API. [predeterminado: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | Configuración de gemini |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | Eliminar el elemento de configuración especificado |


### x gemini --cfg cat

Mostrar el elemento de configuración


- **Uso**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **Uso**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

elegir modelo


- **Uso**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

configurar proxy


- **Uso**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

Punto final de la API. [predeterminado: https://generativelanguage.googleapis.com]


- **Uso**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

Configuración de gemini


- **Uso**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | Token de acceso personal |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | elegir modelo |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | Configuración de proxy |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | Punto final de la API. [predeterminado: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

Token de acceso personal


- **Uso**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

elegir modelo


- **Uso**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

Configuración de proxy


- **Uso**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

Punto final de la API. [predeterminado: https://generativelanguage.googleapis.com]


- **Uso**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

Eliminar el elemento de configuración especificado


- **Uso**:

```sh
x gemini --cfg rm
```