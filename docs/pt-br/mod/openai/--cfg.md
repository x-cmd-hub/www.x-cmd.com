---
url: /pt-br/mod/openai/--cfg.md
---
# x openai --cfg

Gerenciar itens de configuração como chave de API, proxy padrão e muito mais


::: info
- apikey: Definir a chave de API da OpenAI
- model: Definir o modelo da OpenAI
- maxtoken: Definir o número máximo de tokens para o GPT (opcional)
- proxy: Definir o proxy de rede para as requisições de API
:::


## Exemplo

Definir gpt-5.1 como modelo padrão.

```sh
x openai --cfg model="gpt-5.1"
```

Exibe a configuração atual do módulo openai.

```sh
x openai --cfg cat
```

## Uso

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Limpa todas as configurações padrão da sessão atual e volta aos valores padrão do registro de configuração |
| [x openai --cfg cat](#x-openai-cfg-cat) | Liste todos os valores atuais da sessão |


### x openai --cfg clear

Limpa todas as configurações padrão da sessão atual e volta aos valores padrão do registro de configuração


- **Uso**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

Liste todos os valores atuais da sessão


- **Uso**:

```sh
x openai --cfg cat
```