---
url: /pt-br/mod/gemini/--cfg.md
---
# x gemini --cfg

Gerenciar itens de configuração como apikey, etc.


::: info
- apikey: definir a chave de API da chave gemini
- model: definir o modelo do Gemini AI
- temperature: definir a aleatoriedade da geração de texto do Gemini AI
- proxy: definir o proxy de rede para requisições de API
:::


## Exemplo

Definir o modelo padrão como gemini-3-pro-preview.

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

Exibir a configuração atual do módulo gemini.

```sh
x gemini --cfg cat
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | Exibir o item de configuração |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | escolher modelo |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | definir proxy |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | Endpoint da API. [padrão: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | Definindo a configuração do gemini |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | Remover o item de configuração especificado |


### x gemini --cfg cat

Exibir o item de configuração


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

escolher modelo


- **Uso**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

definir proxy


- **Uso**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

Endpoint da API. [padrão: https://generativelanguage.googleapis.com]


- **Uso**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

Definindo a configuração do gemini


- **Uso**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | Token de acesso pessoal |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | escolher modelo |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | Configuração de proxy |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | Endpoint da API. [padrão: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

Token de acesso pessoal


- **Uso**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

escolher modelo


- **Uso**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

Configuração de proxy


- **Uso**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

Endpoint da API. [padrão: https://generativelanguage.googleapis.com]


- **Uso**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

Remover o item de configuração especificado


- **Uso**:

```sh
x gemini --cfg rm
```