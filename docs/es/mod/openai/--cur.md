---
url: /es/mod/openai/--cur.md
---
# x openai --cur

Gestiona los valores predeterminados de la sesión actual


::: info
- apikey: Establecer la clave API de GPT
- model: Establecer el modelo GPT
- maxtoken: Establecer el número máximo de tokens para GPT
- proxy: Establecer el proxy de red para las solicitudes API
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | Establecer la configuración de OpenAI |


### x openai --cur set

Establecer la configuración de OpenAI


- **Uso**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | Clave API |
| [x openai --cur set model=](#x-openai-cur-set-model) | Selección del modelo |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | Establecer el proxy |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | Establecer el número máximo de tokens (opcional) |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | Establecer el endpoint |


### x openai --cur set apikey=

Clave API


- **Uso**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

Selección del modelo


- **Uso**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

Establecer el proxy


- **Uso**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

Establecer el número máximo de tokens (opcional)


- **Uso**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

Establecer el endpoint


- **Uso**:

```sh
x openai --cur set endpoint=
```