---
url: /pt-pt/mod/openai/--cfg.md
---
# x openai --cfg

Gerir itens de configuração como chave de API, proxy predefinido e muito mais


::: info
- apikey: Definir a chave de API da OpenAI
- model: Definir o modelo da OpenAI
- maxtoken: Definir o número máximo de tokens para o GPT (opcional)
- proxy: Definir o proxy de rede para os pedidos à API
:::


## Exemplos

Definir gpt-5.1 como modelo predefinido.

```sh
x openai --cfg model="gpt-5.1"
```

Apresenta a configuração atual do módulo openai.

```sh
x openai --cfg cat
```

## Utilização

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | Limpa todas as configurações predefinidas da sessão atual e volta aos valores predefinidos do registo de configuração |
| [x openai --cfg cat](#x-openai-cfg-cat) | Lista todos os valores atuais da sessão |


### x openai --cfg clear

Limpa todas as configurações predefinidas da sessão atual e volta aos valores predefinidos do registo de configuração


- **Utilização**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

Lista todos os valores atuais da sessão


- **Utilização**:

```sh
x openai --cfg cat
```