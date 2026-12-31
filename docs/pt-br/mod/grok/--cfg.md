---
url: /pt-br/mod/grok/--cfg.md
---
# x grok --cfg

Gerenciar itens de configuração como apikey e modelo

## Uso

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração |
| [x grok --cfg cat](#x-grok-cfg-cat) | Listar todos os valores atuais da sessão |


### x grok --cfg clear

Limpar todos os valores padrão definidos na sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

Listar todos os valores atuais da sessão


- **Uso**:

```sh
x grok --cfg cat
```