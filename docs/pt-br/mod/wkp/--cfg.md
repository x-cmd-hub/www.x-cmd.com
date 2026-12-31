---
url: /pt-br/mod/wkp/--cfg.md
---
# x wkp --cfg

Gerenciar itens de configuração como proxy e endpoint da API


::: info
- proxy: Configurar o proxy de rede para as requisições da API
- endpoint: Definir o endpoint da API para as requisições, não é necessário
:::


## Uso

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Limpar todos os valores padrão da sessão atual e restaurar os valores padrão do registro de configuração |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Obter todos os valores atuais da sessão |


### x wkp --cfg clear

Limpar todos os valores padrão da sessão atual e restaurar os valores padrão do registro de configuração


- **Uso**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Obter todos os valores atuais da sessão


- **Uso**:

```sh
x wkp --cfg cat
```