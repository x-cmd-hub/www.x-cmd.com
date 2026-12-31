---
url: /pt-br/mod/openai/--cur.md
---
# x openai --cur

Gerenciar os valores padrão da sessão atual


::: info
- apikey: Definir a chave de API do GPT
- model: Definir o modelo GPT
- maxtoken: Definir o número máximo de tokens para o GPT
- proxy: Definir o proxy de rede para as requisições de API
:::


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | Definir a configuração da OpenAI |


### x openai --cur set

Definir a configuração da OpenAI


- **Uso**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | Chave de API |
| [x openai --cur set model=](#x-openai-cur-set-model) | Seleção do modelo |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | Definir o proxy |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | Definir o número máximo de tokens (opcional) |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | Definir o endpoint |


### x openai --cur set apikey=

Chave de API


- **Uso**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

Seleção do modelo


- **Uso**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

Definir o proxy


- **Uso**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

Definir o número máximo de tokens (opcional)


- **Uso**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

Definir o endpoint


- **Uso**:

```sh
x openai --cur set endpoint=
```